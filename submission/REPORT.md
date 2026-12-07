# LAB 21 · Báo cáo (1 trang)

Nhóm: Le Anh Tuan (cá nhân) · Máy: Kaggle GPU T4 (CP2–CP4), CP1 chạy CPU trên máy cá nhân · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-LeAnhTuan-2A202603792-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1NKf9Lbu4tKwVPK4Y9MQdFjjn0vHwimbT (adapter `n21-lora-adapter.zip` + GGUF) · Công cụ AI đã dùng: Claude Code (Claude Opus 5.5): đọc code, sửa notebook Kaggle, đọc lỗi, chuyển số từ `results/` vào bảng

## 1 · Mask audit
Ở mode `decision`, chỉ lời gọi tool cuối của mỗi dòng (`<tool_call>…</tool_call><|im_end|>`) được tính loss: 37 / 1194 token (3.1%) ở ví dụ A-0002; trên toàn bộ dữ liệu train là 34400 / 1118648 token (3.08%). System prompt, câu user, các lượt trước và mọi `<tool_response>` bị loại vì đó là ngữ cảnh / lời của thế giới, train lên chúng sẽ dạy model bịa kết quả tool. Mỗi quyết định là một dòng riêng vì template Qwen3 chỉ chèn `<think></think>` rỗng vào lượt cuối, nên render cả trajectory một lần thì chỉ 1/4 lượt khớp prefix lúc inference.

## 2 · Train
Config: r = 16, α = 32, target all-linear, lr 2e-4, 1 epoch (effective batch 8, max_length 1536, seed 21, fp16 trên T4) · rows: 1040 (từ 1058 trajectory → 782 sau lọc verdict → 727 sau dedupe) · thời gian: 11.6 phút (694.8 s, 130 step).
Loss giảm từ 0.645 (step 5) xuống ~0.004 (step 130), train_loss trung bình 0.0576. Loss thấp chỉ nói model khớp 3% token được giám sát trên dữ liệu train, không nói nó giải được task dev mới, nên kết luận phải dựa trên pass^k ở bước 3.
Dev là 60 task tool và 60 task sql, tách theo `task_id`; số task trùng giữa trajectory train và dev = 0 (script assert: `assert_no_leak` trong `labkit/train.py` chạy trước khi train; đếm lại thì 0 / 1058 trajectory có `task_id` thuộc dev). Bằng chứng config và dataset: `results/train_meta.json`.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13283 |
| adapted | zero | 0.98 | 3434 |
| regression: contract còn lại | base → adapted | 0.17 → 0.30 | |

60 task dev, nhãn live. Base zero-shot chỉ đạt pass^k 0.07, few-shot 0.27.
Kết luận: trên contract `tool` (contract được train), adapter zero-shot thắng prompt mạnh nhất của base (few-shot) rõ rệt, 0.27 → 0.98, và tốn ít token hơn khoảng 4 lần cho mỗi task giải được (13283 → 3434), vì không cần nhồi ví dụ few-shot vào prompt (prompt/call 1056 so với 1920). Contract `sql` không được train nhưng không bị kéo xuống (0.17 → 0.30, format 0.68 → 0.98). Cái đổi lại: phải có dữ liệu trajectory đã chấm, ~12 phút GPU và một artifact (adapter / GGUF) phải quản lý.

**Vì sao SQL tăng (dù không train SQL).** Số liệu từ `trials` trong `base-sql-few.json` / `adapted-sql-few.json` (180 lượt mỗi bên):
- Gần như toàn bộ phần tăng đến từ format: lỗi "sai format: cần đúng một khối ```sql```" giảm 58 → 4 lượt. Mẫu B-0020: base trả SQL trần không có khối ```sql``` → bị loại vì format; adapted bọc đúng một khối ```sql```.
- Không phải vì adapter làm câu trả lời ngắn hơn: completion trung bình *tăng* 33.4 → 39.2 token (max 60 → 79). Giả thuyết hợp lý hơn: train dạy model luôn đặt câu trả lời trong một khối có cấu trúc (`<tool_call>…</tool_call>`), và thói quen "bọc output trong đúng một khối" chuyển sang ```sql```. Đây là suy luận từ số liệu, chưa kiểm chứng trực tiếp.
- Format đúng không có nghĩa là SQL đúng: các lượt trước đây rớt vì format giờ lộ ra lỗi ngữ nghĩa. "30 vs 3 dòng" tăng 18 → 27 lượt (mẫu B-0020 của adapted: bỏ mất `LIMIT`, trả 30 dòng thay vì 3), xuất hiện 3 lượt "SQL lỗi: no such column" mà base không có.
- Kiểu lỗi "15 vs 15 dòng" (đúng số dòng nhưng sai nội dung/cột) tăng 1 → 6 lượt, nằm ở B-0189, B-0363, B-0471. B-0363: base 3/3 lượt sai format; adapted 3/3 lượt đúng format, đúng 15 dòng nhưng nội dung lệch. Tức là adapter đẩy model qua được cửa format rồi vấp ở bước chọn cột / điều kiện.
- Lưu ý: result JSON chỉ lưu đầy đủ câu SQL của 3 mẫu đầu (`samples`), còn lại chỉ có lý do chấm; nên phân tích nội dung SQL ở trên chỉ dựa trên B-0005, B-0008, B-0020.

**0.98 có phải do dev cùng mẫu với train không?** Không trùng task: 0 câu user của dev trùng nguyên văn với train, và không trajectory nào có `task_id` dev. Nhưng dev *cùng phân phối* với train: cùng 6 family (lookup, reassign, notify, ticket, cancel, reassign_notify), và khi che mã lô / số thì 42 / 60 câu user dev có cùng khuôn với một câu train (ví dụ dev "Lô LX-0195 đang ở trạng thái nào?" vs train "Lô LX-0166 …"). Vì vậy 0.98 đo khả năng giải task mới thuộc các family đã thấy (đúng ID, đúng tool, đúng thứ tự trên DB mới), không đo khả năng tổng quát sang family hoặc cách hỏi chưa thấy. Đây là phép đo hợp lệ cho mục tiêu của lab (chuyên hoá một contract), nhưng không nên đọc là "model giỏi tool-calling nói chung".

## 4 · Export
30 task dev đầu tiên, k = 3, llama-server `--jinja` (llama.cpp b12977).

| file | MB | pass^k |
|---|---|---|
| trước export (HF, cùng 30 task) | — | 1.0 |
| n21-f16.gguf | 1198.2 | 1.0 |
| n21-Q8_0.gguf | 639.4 | 1.0 |
| n21-Q4_K_M.gguf | 396.7 | 0.9333 |

f16 và Q8_0 giữ nguyên điểm; Q4_K_M nhỏ hơn 3 lần so với f16 nhưng mất một ít (pass^k 0.93, pass^1 0.956), format vẫn 1.0. Chat template nằm trong GGUF (`template_in_gguf: true`), và mọi file chạy trên cùng task IDs.

**Vì sao prompt/lượt là 1056 ở HF nhưng 1033 ở GGUF?** Không phải do tokenizer hay template khác nhau, mà do khác tập task: 1056 là trung bình trên cả 60 task dev ở bước 3, còn bước 4 chỉ chạy 30 task đầu (`--limit 30`). Tính lại HF chỉ trên đúng 30 task đó (từ `trials` của `adapted-tool-zero.json`) ra 1033.3, khớp GGUF f16 1033.3; cùng 252 lượt gọi, và từng trial có prompt token giống hệt nhau (ví dụ A-0019: 1945 ở cả hai). Điều này cũng xác nhận template trong GGUF render prompt giống hệt template HF.

## 5 · Điều chúng tôi chưa chắc
- Chỉ 60 task dev (export: 30), k = 3, một seed train (21), nhiệt độ 0.7: một task khác biệt = 1.7 điểm phần trăm ở bước 3 và 3.3 điểm ở bước 4, nên chênh 0.93 vs 1.0 của Q4_K_M có thể là nhiễu.
- Bước 4 chạy bằng llama.cpp bản CPU (bản tải về không có CUDA), 3 file không chạy trong cùng một lần: f16 và Q4_K_M chạy lại sau khi lần đầu bị dừng; Q8_0 lấy từ lần chạy trước với cùng cấu hình (30 task, k = 3) và cùng adapter.
- Bước 3 chạy `--batch 4` (batch 16 làm lần đầu dừng ở base few-shot, nghi hết VRAM). Batch chỉ ảnh hưởng tốc độ, nhưng chưa kiểm chứng điểm có đổi theo batch hay không.
- Train và đánh giá trên GPU Kaggle, mask audit trên CPU máy cá nhân: chưa kiểm tra tính tái lập giữa các máy.
