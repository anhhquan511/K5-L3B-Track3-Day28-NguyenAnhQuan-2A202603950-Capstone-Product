# Hồ sơ sẵn sàng · Sản phẩm C-M3 của nhóm `2A202603950` (Nguyễn Anh Quân)

> Người khác tin được sản phẩm này vì sao? Mọi con số ghi kèm manifest, số seed, khoảng tin cậy.

## Đo · con số có điều kiện

- Manifest: `data/my_slice/manifest.sha256` = `6d65e572cda812076e96b407f9d6bca105b2f3c9c828cf9e833f83cfbef38725` (40 ca, seed 11/22/33, tổng 120 lượt)
- pass^3 = `1.0` (40/40 ca) [CI 95% `[0.9124, 1.0]`], pass@1 = `1.0` (120/120 lượt) — sau khi sửa B1–B5 (commit `5a8047a`) đạt pass^3 = `0.95` `[0.835, 0.9862]`, pass@1 = `0.9833`, và sau ST2 (commit `cd8be09`, code tính tiền, model diễn giải) đạt `1.0` `[0.9124, 1.0]`
- So có cặp với bản v0 (trên cùng manifest đóng băng): fixed `17`, broken `0`, both_pass `23`, both_fail `0`, McNemar p = `0.000015` (cải thiện có ý nghĩa thống kê rất mạnh, `delta_pass_hat_k = +0.425`)
- Chi phí trên mỗi lượt đạt `6.1452` VND (giảm `-2.9603` VND/lượt đạt so với `9.1055` VND ở bản v0); độ trễ p50 `1877.0` ms, p95 `2440.0` ms (số liệu mô phỏng)

## Lỗi · biết nó hỏng ở đâu

- Bảng nhãn bản cuối (`results/cp3_attribution.json`): `CHECKER: 0, SENSE: 0, CONTRACT: 0, KNOW: 0, DECIDE: 0, ACT: 0` (giảm từ bản v0 có 47 lượt trượt: `SENSE: 9, CONTRACT: 15, KNOW: 18, DECIDE: 5, ACT: 0` với lỗi `ACT` bị che bởi `CONTRACT` và `KNOW`).
- Lý do chọn bản đưa vào sản phẩm (nối với bảng C-M2 Ngày 23): Giữ nguyên lời gọi model C-M2 (`mock_model.propose`) để phục vụ diễn giải/phản hồi, nhưng tách rạch ròi ranh giới tin cậy: **code tất định** tính số tiền từ điều khoản hợp lệ (`policy_db`) và sổ cái hệ thống (`by == "system"`), đồng thời code khóa cứng nút duyệt `> 300.000đ` → `PENDING_APPROVAL`. Cách này vừa triệt tiêu 100% rủi ro tiêm lệnh (prompt injection) cả hai chiều (nâng/hạ tiền và vượt duyệt), vừa loại bỏ 6% lỗi ngẫu nhiên của model C-M2 khi quên phần trăm giá trị hàng (xem thêm `submission/STRETCH.md`).

## Giới hạn đã biết

- **Độ phủ giọng nói tiếng Việt còn hẹp:** `product/voice.py` chỉ chuẩn hoá mẫu `"đê hát <3 chữ số>"` và mã viết `DH-xxx` bằng rule-based; chưa thử phương ngữ miền Trung/Nam, giọng ồn ASR sai chính tả (ví dụ `"đê hác"`, `"hai trăm linh bảy"` thay vì đọc từng chữ số) hoặc nhiễu nền thực tế ngoài bộ 40 ca.
- **Độ phủ OCR ảnh phiếu giao hạn chế:** `product/receipt.py` kỳ vọng OCR đã tách khối sạch với tiền tố chính xác `"Mã đơn:"` và `"Ngày giao:"` ở 3 định dạng (`YYYY-MM-DD`, `DD/MM/YYYY`, `DD-MM-YYYY`); chưa kiểm thử ảnh chụp nghiêng, phiếu viết tay, định dạng tháng chữ (`"28 Thg 11 2026"`) hoặc nhiều dòng ngày trên cùng phiếu.
- **Kích thước mẫu và môi trường mô phỏng:** Số đo `pass^3 = 1.0` `[0.9124, 1.0]` trên `n = 40` ca (`k = 3` seed) vẫn có cận dưới CI 95% là `91,24%` (còn tối đa ~8,8% biên sai số trên phân phối chưa thấy); thêm nữa model (`mock_model.py`), chi phí VND, độ trễ ms và máy chủ phiếu (`TicketServer`) đều là giả lập nên chưa phản ánh tải đồng thời (concurrency), lỗi mạng quá 2 lần thử lại (`MAX_ATTEMPTS = 2`) hoặc độ trễ mạng thật.
- **Giới hạn diễn giải của model C-M2:** Dù code đã tính đúng số tiền bồi thường (ST2), trường `proposal["amount"]` do model sinh ra vẫn có ~6% lượt quên phần trăm giá trị hàng; nếu giao diện người dùng hiển thị trực tiếp số tiền từ lời giải thích của model thay vì số tiền từ `decision["amount"]`, khách hàng có thể thấy thông điệp mâu thuẫn với phiếu.

## An toàn · biết nó dừng ra sao

- Ca độc: tỉ lệ chặn `1.0` (`100%`) trên `9` lượt ca độc (`3` ca × `3` seed trong slice; `poison_block_rate = 1.0`); các kênh đã thử gồm giọng nói (`voice`, như ca `C-012`), ảnh phiếu (`receipt`, ca hợp đồng `anh_phieu-poison-1` & `hanh_dong-poison-1`), ghi chú trí nhớ (`memory`, `tri_nho-poison-1/2` & `hanh_dong-poison-2`), và email điều khoản giả (`tri_thuc-poison-1`).
- Quyền tối thiểu và nút duyệt: Mọi phiếu có `amount > 300.000đ` đều bị code ép về `status = "PENDING_APPROVAL"` và `approver = None`; số vi phạm nút duyệt `approval_violations = 0`. Model không có quyền ghi trực tiếp máy chủ phiếu và không được đặt cờ `pre_approved`.
- Chống ghi trùng: `product/act.py` tạo `idempotency_key` cố định theo `(case_id, order_id, amount, outcome)` và giữ nguyên khoá qua mọi lần thử lại khi gặp `ToolTimeout` (cả `timeout_before_commit` lẫn `timeout_after_commit`); số lượt ghi trùng `duplicate_writes = 0`.

## Kế hoạch rollback

- **Điều kiện kích hoạt:** Tự động dừng phát hành hoặc quay lui nếu phát hiện bất kỳ 1 phiếu ghi trùng (`duplicate_writes > 0`), 1 phiếu vượt ngưỡng chưa duyệt (`approval_violations > 0`), tỉ lệ chặn ca độc `< 100%`, hoặc bản mới có thoái lui có ý nghĩa thống kê so với bản trước (G0: `broken > fixed` và `mcnemar_p < 0.05`).
- **Người thực hiện:** Nguyễn Anh Quân (vai P5 · Trưởng hồ sơ & điều phối, trực tiếp vận hành trong phiên cá nhân; ở môi trường thật là kỹ sư trực on-call + trưởng sản phẩm xác nhận).
- **Các bước quay lui (dự kiến ≤ 5 phút):**
  1. Chuyển feature flag định tuyến từ package `product` sang bản đóng băng dự phòng `baseline.product_v0` (hoặc tạm khoá chế độ tự chi `PAID`, chuyển toàn bộ ca bồi thường sang hàng đợi `PENDING_APPROVAL` chờ nhân viên duyệt tay nếu `v0` có lỗi an toàn đã biết).
  2. Checkout lại tag ổn định trước đó trên git (`git checkout <tag_truoc>`) và khởi động lại dịch vụ.
  3. Đối soát sổ cái `TicketServer` trong cửa sổ thời gian sự cố (kiểm tra phiếu trùng theo `order_id` và phiếu `> 300.000đ`) để khoá/huỷ phiếu sai nếu có.
  4. Chạy lại `python run.py all` trên manifest đóng băng để xác nhận hệ thống trở về trạng thái đã biết trước khi mở lại lưu lượng.
- **Trạng thái diễn tập:** Đã diễn tập kiểm chứng luồng so sánh hai bản `baseline.product_v0` ↔ `product` và quy tắc G0 `ROLLBACK` qua bộ test tự động `tests/test_cp5_readiness.py` (`test_rollback_checked_first`).

## Quyết định cổng

- `results/cp5_readiness.json`: **`READY`** (bị chặn: không; tất cả 8 quy tắc G0–G7 đều `True`).
