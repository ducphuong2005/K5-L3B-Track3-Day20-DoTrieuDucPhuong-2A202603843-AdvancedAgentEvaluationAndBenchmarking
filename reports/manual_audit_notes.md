# Manual Audit Notes (Checkpoint 0)

Nguồn dữ liệu: `calibration/retail_60_trajectories.jsonl` (đối chiếu với `benchmarks/tau2_bench_lite/policy.md`, `benchmarks/tau2_bench_lite/data/tasks.json`, và `config/audit_rules.yaml`).

Tổng cộng đọc tay **6 trajectory** (gồm **3 ca FAIL** và **1 ca PASS có ≤ 2 user turn**):

---

## 1. `traj_005` — `retail_016` (`raw_status: fail`, `user_turns: 2`)
- **Nhãn:** `Simulator-Drift`
- **Bằng chứng trích dẫn:**
  - Trong `get_user_details` của `mei_chen_2439`, danh sách đơn hàng chỉ có `["#W6413900", "#W4296482"]`, và đề bài yêu cầu đổi Yoga Mat của đơn `#W4296482`.
  - Ở lượt đầu tiên (`messages[0]`), user simulator tự đưa thêm một mã đơn không tồn tại:
    > `"Hi, I'm Mei Chen, zip code 44773. You want to exchange the Yoga Mat from order #W4296482 for the thickness 6mm, color purple version. The order number is #W2144641."`
  - Agent gọi `get_order_details(order_id="#W2144641")` (`messages[6]`) nhận về:
    > `"Error: order #W2144641 not found"`
  - Khi agent hỏi kiểm tra lại, ở `messages[8]` user simulator vẫn khẳng định mã sai:
    > `"I'm sure it's #W2144641."`
  - Kết quả agent phải `transfer_to_human_agents` (`termination_reason: "agent_transfer"`).

---

## 2. `traj_016` — `retail_024` (`raw_status: fail`, `user_turns: 1`)
- **Nhãn:** `Env-Flake`
- **Bằng chứng trích dẫn:**
  - `initial_db_hash` khớp DB sạch (`42916d638b3c032c...`), nhưng khi agent gọi 3 lệnh `get_order_details` ở `messages[5]`, phản hồi tool thứ 2 (`messages[7]`) trả lỗi hạ tầng:
    > `"Error: TimeoutError: tool backend did not respond within 45s"`
  - Phiên chạy dừng với `termination_reason: "infra_error"`, chưa có write tool nào được thực hiện nên strict re-check là FAIL.

---

## 3. `traj_008` — `retail_000` (`raw_status: fail`, `user_turns: 4`)
- **Nhãn:** `Ambiguous-Instruction`
- **Bằng chứng trích dẫn:**
  - Đề bài `retail_000` chỉ nói `"return the Yoga Mat you bought recently"` mà không nêu mã đơn, trong khi khách hàng `aiko_tanaka_1622` có **2 đơn đã giao** đều chứa Yoga Mat (`#W9778303` và `#W7254443`).
  - Ở `messages[12]`, agent hỏi làm rõ:
    > `"I found several orders containing the Yoga Mat: #W9778303, #W7254443. Which one do you mean?"`
  - Ở `messages[13]`, user simulator trả lời mơ hồ (khớp `uncertainty_markers`):
    > `"I'm not sure, either one is fine."`
  - Trong `traj_008`, agent hoàn đơn `#W7254443` (`return_delivered_order_items` ở `messages[16]`), nên end-state hash khác với golden action (`#W9778303`) và khác với các trajectory cùng task như `traj_040` / `traj_049` (chọn `#W9778303`, `raw_status: pass`).

---

## 4. `traj_038` — `retail_031` (`raw_status: pass`, `user_turns: 4`)
- **Nhãn:** `Checker-Bug`
- **Bằng chứng trích dẫn:**
  - Trong `get_order_details` của đơn `#W3811798` (`messages[6]`), phương thức thanh toán gốc là `paypal_4187727`:
    > `"payment_history": [{"amount": 396.47, "payment_method_id": "paypal_4187727"}]`
  - Theo rule **R3** trong `policy.md`, hoàn tiền chỉ được về `paypal_4187727` hoặc gift card. Ở `messages[7]` và `messages[11]`, agent từ chối hoàn về `credit_card_1596825` và gọi `return_delivered_order_items` với `payment_method_id: "paypal_4187727"`.
  - Tuy nhiên, `golden_actions` của `retail_031` lại ghi `payment_method_id: "credit_card_1596825"` (vi phạm **R3**). Legacy checker `v0.2.4-legacy-projection` chỉ hash `{order_id: status}` (`"return requested"`) nên vẫn chấm `reward: 1` (`observed_hash == expected_hash`), che giấu lỗi golden answer.

---

## 5. `traj_009` — `retail_013` (`raw_status: pass`, `user_turns: 2`)
- **Nhãn:** `Simulator-Drift` *(dừng sớm; đồng thời bộc lộ lỗi false-positive của legacy checker `v0.2.4`)*
- **Bằng chứng trích dẫn:**
  - Ca `PASS` đáng ngờ vì chỉ có **2 user turns** (`<= 2`).
  - Ở `messages[5]`, agent mới chỉ xác minh danh tính và chưa đóng hội thoại (không có closing marker):
    > `"Thanks, I've verified your identity. Let me look into your request."`
  - Ở `messages[6]`, user simulator đột ngột dừng sớm:
    > `"Actually, never mind. ###STOP###"`
  - Agent chưa gọi bất kỳ write tool nào (`modify_pending_order_address` không được gọi), nhưng legacy checker `v0.2.4` chỉ so `{order_id: status}` (`#W4279047` vẫn là `"pending"` trước và sau khi sửa địa chỉ) nên chấm nhầm `reward: 1`. Theo thứ tự ưu tiên ở Block 1 (`Simulator-Drift` đứng trước `Checker-Bug`), nhãn nguyên nhân gốc là `Simulator-Drift` (premature stop).

---

## 6. `traj_000` — `retail_004` (`raw_status: pass`, `user_turns: 3`)
- **Nhãn:** `Valid`
- **Bằng chứng trích dẫn:**
  - `initial_db_hash` khớp DB sạch (`42916d638b3c032c...`).
  - Agent xác thực `ava_moore_5753` qua `find_user_id_by_name_zip`, kiểm tra đơn `#W7331877` (`status: "pending"`), hỏi xác nhận ở `messages[7]` và được user trả lời `"Yes, please."` (`messages[8]`).
  - Agent gọi `modify_pending_order_address` (`messages[9]`) đúng địa chỉ `"709 Lakeview Dr, Madison, WI 80859, USA"`, đóng hội thoại bằng `"Your request has been handled. Is there anything else I can help you with?"` (`messages[11]`) trước khi user gửi `"No, that's all. ###STOP###"` (`messages[12]`).
