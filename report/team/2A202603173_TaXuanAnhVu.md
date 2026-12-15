# Báo cáo cá nhân — Tạ Xuân Anh Vũ
- MSSV: 2A202603173
- Nhóm: HUANHOAHONG
- Vai trò: Nhóm trưởng, tự động hóa, tích hợp.

## Phần việc đã thực hiện (có AI hỗ trợ)
- Chuẩn bị dữ liệu, chia 40 episode theo mã `HUANHOAHONG`, kiểm mẫu khớp giao diện `error_triage.html`. Công cụ `tools/day28_team.py` tái lập v1/v2 và cắt lát; kết quả lưu tại `ket-qua/metrics_repro.md` và `ket-qua/slices.md`. Bộ kiểm thử gốc đạt 9/9.
- Phân tích và kiểm chứng trực tiếp trên giao diện `error_triage.html` 8/8 episode phần Vũ (`5 MDL, 2 LBL, 1 SNS`), đối chiếu v1/v2 và frame lân cận (`UI_CHECK_LOG.md`).
- Nhận phản biện 5/5 ID từ Minh (đồng ý 4 MDL, 1 LBL), phản biện xong 5/5 ID được giao (3 ID của Văn và 2 ID của Minh trong `PHAN_BIEN.md`).
- Hợp nhất 40/40 episode (`MDL 21, SNS 9, LBL 7, PRC 3`), rà và xuất `ket-qua/triage.json`, `ket-qua/fixes.csv` (2 thao tác xóa nhãn trùng `L1459` f33 và `L1144` f7), hoàn thiện `report/team/group_report.md`, `ket-qua/decision.md` và 5 slide `ket-qua/present.pdf`.

## Kiểm chứng và điều rút ra
- Số đo tái lập: recall giảm từ `5683/6816 (83.38%)` xuống `5438/6816 (79.78%)` (`-3.59` điểm phần trăm); `class 5` giảm `441/522 → 231/522` chứa `210/245` TP mất trên cùng hộp/frame.
- Điều rút ra: loại episode không tự quyết định nguyên nhân gốc — cần phân biệt nhãn chồng/đổi ID (`LBL`), co chiều dài `0.620×` ở `class 3` (`MDL`), mất điểm theo vùng (`SNS`) và lệch đồng bộ `1` frame ở `sequence_03` (`PRC`) bằng số đo đa frame thay vì chỉ nhìn điểm BEV rút gọn.
- *Ghi chú minh bạch:* Phần thực thi công cụ, kiểm giao diện và soạn hồ sơ có AI hỗ trợ theo cho phép của coach; người học tự chịu trách nhiệm kiểm lại và nộp link repo + exit ticket trên LMS.
