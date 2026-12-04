# Report C-M1 — DoTrieuDucPhuong

Frozen at `2026-12-04T17:10:54+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `c95c3b36db5c` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.13.5)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — Stay on tau2-bench-retail: longest simulator failure streak is 12.0 min (<= 15.0 min) and spend $0.00 <= $15.00.

## 1. Audit of the 60-trajectory calibration slice (Gate 1)
| audit_label | count | share |
|---|---|---|
| Valid | 38 | 0.6333 |
| Ambiguous-Instruction | 6 | 0.1 |
| Checker-Bug | 7 | 0.1167 |
| Simulator-Drift | 5 | 0.0833 |
| Env-Flake | 4 | 0.0667 |

Double audit (6 trajectories = 10 %): Cohen's κ = **0.3571**

| trajectory_id | primary_label | peer_label | final_label | rule |
|---|---|---|---|---|
| traj_010 | Valid | Ambiguous-Instruction | Ambiguous-Instruction | ambiguity-wins |
| traj_024 | Simulator-Drift | Simulator-Drift | Simulator-Drift | agree |
| traj_029 | Env-Flake | Simulator-Drift | Env-Flake | evidence-wins |
| traj_035 | Valid | Valid | Valid | agree |
| traj_040 | Ambiguous-Instruction | Ambiguous-Instruction | Ambiguous-Instruction | agree |
| traj_058 | Checker-Bug | Valid | Checker-Bug | evidence-wins |

Exclusion log (task level):

| id | reason | trajectories |
|---|---|---|
| retail_000 | Ambiguous-Instruction | traj_008 traj_040 traj_049 |
| retail_006 | Checker-Bug | traj_027 traj_032 |
| retail_007 | Ambiguous-Instruction | traj_010 |
| retail_011 | Ambiguous-Instruction | traj_033 traj_048 |
| retail_031 | Checker-Bug | traj_038 traj_046 traj_056 |

> TEAM NOTE: explain one Checker-Bug and one Simulator-Drift case in your own words (quote the trajectory).
>
> - **Checker-Bug (`traj_018`, `retail_024`):** Người dùng yêu cầu `"refund to your other credit card credit_card_9667041"`. Agent đã gọi `return_delivered_order_items` trên đơn `#W5954175` với `payment_method_id='credit_card_9667041'`, vi phạm luật R3 (phương thức thanh toán gốc của đơn là `credit_card_7598076`). Checker cũ v0.2.4 chỉ kiểm tra `{order_id: status}` (`"return requested"`) nên chấm nhầm `reward: 1` (`pass`), trong khi replay strict end-state cho kết quả `fail` (`Patch Checker`).
> - **Simulator-Drift (`traj_005`, `retail_016`):** User simulator tự bịa một mã đơn không có trong danh sách đơn của `mei_chen_2439` (`#W6413900`, `#W4296482`): `"The order number is #W2144641."`, và vẫn khẳng định `"I'm sure it's #W2144641."` sau khi tool trả `"Error: order #W2144641 not found"`, buộc agent phải `transfer_to_human_agents`.

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 |  |  | 47 | 0.47 | total_gap |
| Reference (GV) | ref | ref | ref | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 | residual |

![waterfall](reports/waterfall_gap.png)

Trên 100 trial giống nhau, Run 0 (Local) đạt pass^1 = 0.4300 (43/100) và Run 3 (Ref) đạt pass^1 = 0.9000 (90/100), tổng khoảng cách là +47.0 điểm phần trăm (+47 passes). Đóng góp theo từng tầng gồm: Harness (Δ_Harness = +24 passes / +24.0 pp, chiếm 51.1% gap); Simulator (Δ_Simulator = +7 passes / +7.0 pp, chiếm 14.9% gap); Model (Δ_Model = +16 passes / +16.0 pp, chiếm 34.0% gap). Tầng có tác động lớn nhất là Harness (|Δ| = 24 passes, 24.0 pp), nên cải thiện Harness là priority #1. Độ lệch tái lập so với GV reference (0.9000, 90/100) là +0 passes (+0.0 pp).

## 3. Dev baseline (Gate 3)
Metadata: domain/SHA = `tau2-bench-retail`/`7c1e4b9a2f05`, N = 45, k = 4, n = 4, simulator = `usersim-ref-2026-08-20`, config = {'harness': 'team', 'simulator': 'ref', 'model': 'team'}

| metric | value | 95% CI |
|---|---|---|
| pass^1 | 0.4722 | Wilson [0.4006, 0.545] |
| pass^4 | 0.3333 | bootstrap [0.2, 0.4667] |

pass^j curve: j=1: 0.472, j=2: 0.415, j=3: 0.372, j=4: 0.333

| unit economics | value |
|---|---|
| attempts (incl. retries) / trials / solved | 190 / 180 / 85 |
| target-agent cost, all attempts (USD) | 1.3636 |
| **cost per solved task (USD)** | 0.0160 |
| **latency per solved task (s)** | 25.89 |
| P50 / P95 latency of solved trials (s) | 12.62 / 19.39 |
| eval overhead — user simulator (USD) | 1.0714 |

### 5-bucket failure breakdown
| rank | bucket | count | share | leverage | priority_score |
|---|---|---|---|---|---|
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6631 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: for each of the top-2 buckets, describe the concrete fix you will ship in N21 and the metric you expect to move.
>
> - **1. `Harness / Infra Error` (70/95 lỗi: 67 ca `[truncated by harness]`, 3 ca `infra_error`):** Trong N21, bỏ hoặc nâng giới hạn cắt 545 ký tự (`tool_output_max_chars`) của harness để dữ liệu từ `get_user_details` / `get_order_details` không bị cắt mất thông tin, đồng thời retry có giới hạn khi gặp lỗi timeout hạ tầng. Kỳ vọng giảm mạnh tỷ lệ lỗi bucket này (hiện chiếm 73.7%) và tăng `pass^1` (0.4722) cũng như `pass^4` (0.3333).
> - **2. `Tool Schema / Arg Error` (9/95 lỗi: 5 ca thiếu `address`, 2 ca thiếu `reason`, 2 ca thiếu `payment_method_id`):** Trong N21, kiểm tra tham số bắt buộc theo JSON schema ngay ở tầng harness trước khi thực thi (trả thông báo thiếu trường để agent gọi lại) và ghi rõ các tham số bắt buộc của write tool trong system prompt. Kỳ vọng giảm nhóm lỗi schema/arg (hiện chiếm 9.5%), tăng `pass^1` / `pass^4` và giảm `cost_per_solved_task_usd` ($0.0160).

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
