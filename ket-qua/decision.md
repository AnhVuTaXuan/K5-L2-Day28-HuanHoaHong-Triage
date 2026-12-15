# Quyết định nhóm — HUANHOAHONG (Day 28)

Đã hoàn tất phân loại `40/40` episode (`MDL 21 · SNS 9 · LBL 7 · PRC 3`), phản biện chéo `15/15` ID (Vũ/Văn/Minh) và kiểm tra bảng sửa nhãn `2/30` dòng trên `error_triage.html`.

| Đối tượng | Quyết định | Căn cứ | Điều kiện / người thực hiện |
| --- | --- | --- | --- |
| Mô hình v2 | **Hold** | Recall giảm `3.59` điểm phần trăm (`83.38% → 79.78%`), class 5 giảm `40.23` điểm (`210/245` TP mất); IDSW `49 → 94`; co chiều dài class 3 còn `0.620×` v1 trên `125/125` cặp khớp; `21/40` episode mẫu thuộc `MDL`. | Đội mô hình kiểm detector class 5, giải mã/hậu xử lý kích thước class 3 và logic association tracker trước khi phát hành lại. |
| Bộ nhãn | **Sửa chọn lọc (2 dòng)** | Có `7/40` episode nghi `LBL` (nhãn trùng/hoán đổi ID/thiếu đoạn). Đã chốt `2` thao tác xóa nhãn trùng rõ ràng (`L1459` f33 ở `sequence_05` và `L1144` f7 ở `sequence_03`) trong `ket-qua/fixes.csv`. | Giữ nguyên các cặp nghi đổi ID (`1423/1427`, `1324/1329`), nhãn chồng tách ở f56 (`1385/1404`) và ca 0 điểm để rà thêm; chờ coach chấm điểm cải thiện sau khi nộp. |
| Pipeline / cảm biến | **Kiểm tra đồng bộ & vùng mất điểm** | Có `9/40` episode `SNS` (mất điểm theo vùng/che khuất) và `3/40` `PRC` (dịch `t→t+1` ở `sequence_03` f22–30 nâng khớp `9/118 → 109/118`). | Đội dữ liệu/pipeline đối chiếu timestamp đồng bộ LiDAR–nhãn ở `sequence_03` và kiểm tra vùng che khuất/góc quét LiDAR; không tự xóa nhãn chỉ vì 0 điểm. |

*Lưu ý:* Hold là đề xuất dựa trên bằng chứng đối chiếu 5 sequence hiện có, không khẳng định mô hình không dùng được trong mọi ngữ cảnh nếu tiêu chí release thực tế đặt trọng số khác.
