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

Trong mẫu A-0002, chế độ decision chỉ tính loss cho lời gọi assign_vehicle cuối cùng và token kết thúc; system, user, các quyết định trước và tool result chỉ làm ngữ cảnh. Tool result là quan sát do môi trường trả về, nên tính loss trên phần này sẽ dạy model tự sinh quan sát thay vì gọi tool để lấy dữ liệu. Chế độ everything tính loss trên toàn bộ chuỗi, khiến mục tiêu huấn luyện bao gồm cả những phần model không cần sinh khi suy luận. Tách mỗi quyết định thành một dòng giúp prompt inference là prefix của text training, tránh sự khác biệt ở các lượt giữa khi render cả trajectory.

Ghi chú: Codex hỗ trợ soạn phần giải thích từ output thực; người nộp cần tự đọc, hiểu và xác nhận theo RULES.md.
