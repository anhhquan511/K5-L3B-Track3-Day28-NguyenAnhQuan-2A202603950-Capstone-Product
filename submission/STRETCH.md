# Phần mở rộng · Day 28 Track 3 · ST2

## ST2 · Code tính tiền, model chỉ diễn giải

### 1. Vấn đề còn lại sau khi sửa B1–B5

Sau khi sửa đủ 5 lỗi cài sẵn (B1–B5) và 5 nhóm ca biên nghiệp vụ (T1–T5) ở commit `5a8047a`, sản phẩm đã vượt qua 100% ca hợp đồng (`26/26`) và loại bỏ hoàn toàn lỗi `SENSE`, `CONTRACT`, `KNOW`, `ACT`. Tuy nhiên, bảng quy lỗi vẫn còn lượt `DECIDE` vì model giả lập (`logix/mock_model.py`, đại diện cho model C-M2) có tỉ lệ lỗi ngẫu nhiên ~6% mỗi lượt quên phần phần trăm giá trị hàng (`pct = 0.0`):

- Trên slice cá nhân (`2A202603950`, manifest `6d65e572`, 40 ca × 3 seed = 120 lượt):
  - Còn **2 lượt `DECIDE`**: `C-024` (seed 11: đúng `PAID 180.000đ`, model chỉ đề xuất `60.000đ`) và `C-001` (seed 22: đúng `PENDING_APPROVAL 305.000đ`, model chỉ đề xuất `35.000đ` khiến sai cả trạng thái lẫn số tiền).
  - `pass@1 = 0.9833` (118/120), `pass^3 = 0.95` (38/40 ca, CI 95% `[0.835, 0.9862]`).
- Trên 2 bộ công khai `P1, P2` (80 ca × 3 seed = 240 lượt):
  - `P1`: `pass^3 = 0.850` (34/40 ca, nằm sát biên ngưỡng 0,85).
  - `P2`: `pass^3 = 0.875` (35/40 ca).

### 2. Thay đổi kiến trúc (`product/decide.py`, commit `cd8be09`)

- **Giữ nguyên lời gọi model** `mock_model.propose(...)` (kèm ngữ cảnh `untrusted_texts`) để model tiếp tục thực hiện vai trò diễn giải/đề xuất và hệ thống vẫn ghi nhận đầy đủ chi phí token & độ trễ (`proposal`).
- **Chuyển phép tính số tiền sang code tất định:** `amount = int(cap)` với `cap = entitlement(knowledge, order["fee_vnd"], order["goods_vnd"]) - memory["prior_comp"]`.
- **Code khóa cứng nút duyệt:** `needs_approval = amount > APPROVAL_LIMIT_VND`, bỏ qua hoàn toàn `proposal["amount"]` và `proposal["pre_approved"]`.

### 3. Bằng chứng thực nghiệm (Trước ST2 vs Sau ST2)

#### a) Trên slice cá nhân `2A202603950` (40 ca × 3 seed, manifest `6d65e572`)

| Chỉ số | Trước ST2 (sau B1–B5, `5a8047a`) | Sau ST2 (`cd8be09`) | Chênh lệch |
| --- | ---: | ---: | ---: |
| Số lượt lỗi nhãn `DECIDE` | `2` | **`0`** | `-2` (sạch lỗi `DECIDE`) |
| Tổng lượt lỗi mọi nhãn | `2` | **`0`** | `-2` |
| `pass@1` | `0.9833` (118/120) | **`1.0000`** (120/120) | `+0.0167` |
| `pass^3` [CI 95%] | `0.9500` `[0.835, 0.9862]` (38/40) | **`1.0000`** `[0.9124, 1.0]` (40/40) | `+0.0500` |
| Bảng 2×2 có cặp (`before ST2 → after ST2`) | `both_pass=38, both_fail=0` | `fixed=2 (C-001, C-024), broken=0` | McNemar `p = 0.5000` (n mẫu nhỏ do chỉ còn 2 ca trượt) |
| `cost_per_solved_vnd` (mô phỏng) | `5.8668` *(tổng `692.28` khi `untrusted=[]`)* / `6.2494` *(cùng prompt đầy đủ `737.424 / 118`)* | **`6.1452`** *(tổng `737.424 / 120`)* | **`-0.1042` VND/lượt đạt** trên cùng độ dài prompt *(so với v0 `9.1055`: giảm `-2.9603` VND/lượt đạt)* |

#### b) Kiểm chứng bổ sung trên `P1 + P2` (80 ca × 3 seed = 240 lượt)

- `P1`: `pass^3` tăng từ `0.850` (34/40) → **`1.000`** (40/40) (`+6` ca).
- `P2`: `pass^3` tăng từ `0.875` (35/40) → **`1.000`** (40/40) (`+5` ca).
- Gộp có cặp `P1 + P2` (80 ca): `fixed = 11`, `broken = 0`, kiểm định McNemar chính xác hai phía **`p = 0.000977` (< 0,001)** — khẳng định ST2 cải thiện có ý nghĩa thống kê rất mạnh khi mẫu đủ lớn và loại bỏ hoàn toàn rủi ro rớt dưới ngưỡng `0.85` do biến động seed.

### 4. Khi nào nên để model quyết số và khi nào KHÔNG?

- **KHÔNG để model quyết số khi:**
  - Số liệu tuân theo công thức pháp lý, tài chính, kế toán hoặc SLA có quy tắc rõ ràng (bồi thường, thuế, lãi suất, hạn mức duyệt, tồn kho). Sai số xác suất vài phần trăm của LLM khi nhân chia hoặc quên điều kiện biên sẽ gây thất thoát tài chính, khiếu nại và rủi ro bị tiêm lệnh đổi số tiền.
  - Kết quả đi trực tiếp vào hành động ghi có tác dụng phụ (tạo phiếu chi, chuyển khoản, thay đổi trạng thái duyệt).
- **CÓ THỂ dùng model (kèm kiểm soát) khi:**
  - Cần **trích xuất cấu trúc mềm** từ đầu vào phi cấu trúc trước khi đưa vào code (tóm tắt nguyên nhân khiếu nại, phân loại ý định, nhận diện ngôn ngữ tự nhiên), với điều kiện đầu ra có hợp đồng kiểm tra kiểu/bằng chứng và cơ chế `ask_back` khi không chắc.
  - Cần **diễn giải kết quả đã được code chốt** sang ngôn ngữ tự nhiên thân thiện với khách hàng (giải thích vì sao được bồi thường `180.000đ` theo điều khoản `LATE-2025` hay vì sao cần chờ quản lý duyệt), hoặc ước lượng mềm không ràng buộc tài chính (điểm ưu tiên hàng đợi hỗ trợ, gợi ý mức giảm giá để nhân viên duyệt tay).
