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

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13283 |
| adapted | zero | 0.98 | 3434 |
| regression: contract còn lại | base → adapted | 0.17 → 0.30 | |

60 task dev, nhãn live. Base zero-shot chỉ đạt pass^k 0.07, few-shot 0.27.
Kết luận: trên contract `tool` (contract được train), adapter zero-shot thắng prompt mạnh nhất của base (few-shot) rõ rệt, 0.27 → 0.98, và tốn ít token hơn khoảng 4 lần cho mỗi task giải được (13283 → 3434), vì không cần nhồi ví dụ few-shot vào prompt (prompt/call 1056 so với 1920). Contract `sql` không được train nhưng không bị kéo xuống (0.17 → 0.30, format 0.68 → 0.98). Cái đổi lại: phải có dữ liệu trajectory đã chấm, ~12 phút GPU và một artifact (adapter / GGUF) phải quản lý.

## 4 · Export
30 task dev đầu tiên, k = 3, llama-server `--jinja` (llama.cpp b12977).

| file | MB | pass^k |
|---|---|---|
| trước export (HF, cùng 30 task) | — | 1.0 |
| n21-f16.gguf | 1198.2 | 1.0 |
| n21-Q8_0.gguf | 639.4 | 1.0 |
| n21-Q4_K_M.gguf | 396.7 | 0.9333 |

f16 và Q8_0 giữ nguyên điểm; Q4_K_M nhỏ hơn 3 lần so với f16 nhưng mất một ít (pass^k 0.93, pass^1 0.956), format vẫn 1.0. Chat template nằm trong GGUF (`template_in_gguf: true`), và mọi file chạy trên cùng task IDs.

## 5 · Điều chúng tôi chưa chắc
- Chỉ 60 task dev (export: 30), k = 3, một seed train (21), nhiệt độ 0.7: một task khác biệt = 1.7 điểm phần trăm ở bước 3 và 3.3 điểm ở bước 4, nên chênh 0.93 vs 1.0 của Q4_K_M có thể là nhiễu.
- Bước 4 chạy bằng llama.cpp bản CPU (bản tải về không có CUDA), 3 file không chạy trong cùng một lần: f16 và Q4_K_M chạy lại sau khi lần đầu bị dừng; Q8_0 lấy từ lần chạy trước với cùng cấu hình (30 task, k = 3) và cùng adapter.
- Bước 3 chạy `--batch 4` (batch 16 làm lần đầu dừng ở base few-shot, nghi hết VRAM). Batch chỉ ảnh hưởng tốc độ, nhưng chưa kiểm chứng điểm có đổi theo batch hay không.
- Train và đánh giá trên GPU Kaggle, mask audit trên CPU máy cá nhân: chưa kiểm tra tính tái lập giữa các máy.
