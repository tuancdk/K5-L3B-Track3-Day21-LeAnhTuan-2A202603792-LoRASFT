# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

- Ở mode `decision`, loss chỉ rơi vào quyết định cuối của dòng: lời gọi `assign_vehicle` (LX-0260 → XL-89) cùng `<|im_end|>`, tức 37 / 1194 token (3.1%). System prompt (luật, schema tool), câu của user, các lượt gọi tool trước đó và mọi `<tool_response>` chỉ là ngữ cảnh: model đọc chúng nhưng không bị phạt trên chúng.
- Tool result không được tính loss vì đó là lời của thế giới (database trả về), không phải lời của model. Nếu train lên nó, model sẽ học cách tự viết ra kết quả tool, tức là bịa observation thay vì gọi tool thật và đọc kết quả.
- Nếu dùng mode `everything` thì cả 1194 token đều mang loss: model phải học thuộc system prompt lặp lại ở mọi dòng và dữ liệu DB cụ thể, còn tín hiệu từ 37 token quyết định gần như bị chìm. Mode `all-assistant` (106 token) thì nằm ở giữa: vẫn học các lượt assistant trước đó dù chúng đã có dòng train riêng.
- Render cả trajectory một lần thì chỉ 1/4 lượt có prompt inference là prefix của text train, vì template Qwen3 chỉ chèn khối `<think></think>` rỗng vào lượt assistant cuối. Đó là lý do mỗi quyết định thành một dòng riêng: lúc train, mỗi quyết định được thấy đúng prefix mà nó sẽ gặp lúc inference (kiểm tra prefix = True).
