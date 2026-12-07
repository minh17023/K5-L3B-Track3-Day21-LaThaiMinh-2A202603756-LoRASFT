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

Ở chế độ chuẩn `decision`, hàm mất mát chỉ tính trên đúng quyết định cuối cùng của trợ lý là khối `<tool_call>...</tool_call><|im_end|>` với 37/1194 token (3.1%), còn toàn bộ system prompt, 6 tool schema, yêu cầu của người dùng, các lượt gọi tool trước, kết quả `<tool_response>` và khối `<think></think>` rỗng đều được mask bằng `-100` để chỉ làm ngữ cảnh đọc. Phần kết quả trả về từ công cụ (`<tool_response>`) tuyệt đối không được mang loss vì đây là dữ liệu quan sát do môi trường SQLite trả về chứ không phải lời của model; nếu tính loss lên đó, model sẽ bị dạy cách tự bịa ra observation giả thay vì phát `<|im_end|>` để dừng lại chờ hệ thống thực thi tool thật. Nếu dùng mode `everything` (1194/1194 token = 100%), hơn 96% tín hiệu gradient bị nhiễu và lãng phí vào việc học thuộc lòng luật hệ thống, câu hỏi của khách hàng cùng dữ liệu JSON từ database. Ngoài ra, trên `Qwen3-0.6B`, nếu gộp cả trajectory vào một dòng với `all-assistant` (106/1194 token) thì chỉ có 1/4 lượt khớp prefix lúc chạy thật do chat template chỉ chèn khối `<think>...</think>` rỗng ở lượt assistant cuối; vì vậy cách tách mỗi quyết định thành một dòng riêng với `mode="decision"` là bắt buộc để prompt lúc inference luôn là prefix chính xác của chuỗi huấn luyện.
