# Thành viên và phân công · Day 28 Track 3

- Tên nhóm: Cá nhân — Nguyễn Anh Quân (1 thành viên đảm nhiệm đủ 5 vai P1–P5)
- Mã nhóm (ghi giống hệt trong `TEAM.txt`): `2A202603950`
- Ghi chú: MSHV đầy đủ `2A202603950` (phần chữ số `202603950`, chữ số cuối `0` → lát cắt cá nhân `spoken_zero` / B1). Bảng dưới tách theo 3 cụm vai do cùng 1 học viên đảm nhiệm để khớp kiểm tra tự động của `run.py` (FROZEN).

| Họ và tên | MSHV | Vai | Phần việc |
| --- | --- | --- | --- |
| Nguyễn Anh Quân | 202603950 | P1, P3 | `starter/contracts.py`, `starter/attribution.py` (CP1, CP3) |
| Nguyễn Anh Quân | 202603950 | P2 | `starter/full_chain.py`, `starter/compare.py` (CP2, CP4 so cặp) |
| Nguyễn Anh Quân | 202603950 | P4, P5 | `product/*.py`, `starter/readiness.py`, `submission/*` (CP0, CP4 sửa lỗi, CP5, CP6) |

| Mã | Vai | Dẫn chặng | Việc chính |
| --- | --- | --- | --- |
| P1 | Trưởng hợp đồng | CP1 (15–55′) | `starter/contracts.py`; mỗi ranh giới có ca đúng, thiếu, độc |
| P2 | Trưởng đo | CP2, CP4 so cặp | `starter/full_chain.py`, `starter/compare.py`; mọi số có k, n, CI |
| P3 | Trưởng quy lỗi | CP3 (90–125′) | `starter/attribution.py`; bảng nhãn trước/sau, lý do chọn chỗ sửa |
| P4 | Trưởng sửa sản phẩm | CP4 (125–170′) | `product/*.py`; mỗi lỗi một commit, chạy lại `all` sau mỗi lỗi |
| P5 | Trưởng hồ sơ và demo, điều phối | CP0, CP5, CP6 | `starter/readiness.py`, `READINESS.md`, `DEMO_SCRIPT.md`; giữ giờ và tag |

Nhóm 4 người: P2 kiêm P5. Nhóm 3 người: P1 kiêm P3, P2 kiêm P5. Ở CP4, cả nhóm cùng đọc bảng quy lỗi; P4 sửa, một người khác đọc lại diff trước khi commit.

Điền tệp này trước phút 15. Cột MSHV chỉ ghi chữ số: `submit-check` dùng nó để tìm `submission/INDIVIDUAL/<MSHV>.md` của từng người, và chữ số cuối chọn lát cắt phân tích cá nhân.
