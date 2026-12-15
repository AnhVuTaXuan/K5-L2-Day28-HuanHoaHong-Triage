# Báo cáo cá nhân · Day 28

- Đinh Hữu Minh · 2A202603129
- Nhóm HUANHOAHONG · Kiểm chứng, phân loại và rà đề xuất sửa nhãn

## Việc đã thực hiện

Ở T4, phần được giao gồm 16/40 episode. Kết quả đối chiếu hai phiên bản ở IoU 0,3 gồm 8 MDL, 4 SNS, 2 LBL và 2 PRC. Hồ sơ nội bộ gồm triage_final.json và PHAN_BIEN.md. Đã đối chiếu 5/5 episode với bản nháp của nhóm trưởng. Đồng ý 4 MDL và 1 LBL, trong đó 2 MDL còn tạm thời vì dữ liệu hiển thị thưa.

Ở T5, một đề xuất xóa nhãn trùng đã qua kiểm tra cú pháp của giao diện. Hai hộp có IoU BEV trên 0,99 và cùng số điểm LiDAR. Cần rà lại cùng nhóm trước khi đưa vào bảng sửa cuối. Ở T6, ba nhận định tổng hợp được ghi trong NHAN_DINH.md.

Các đường dẫn đích sau khi nhóm trưởng tích hợp là [phân loại](../../ket-qua/triage.json), [sửa nhãn](../../ket-qua/fixes.csv) và [báo cáo nhóm](group_report.md).

## Kiểm chứng và điều đã học

Trong một đoạn 9 frame, cả hai phiên bản chỉ khớp 9/118 hộp. Giữ nguyên ngưỡng IoU và nhãn, đổi sang dự đoán v2 của frame kế tiếp cho 109/118 cặp khớp. Dịch tới hai frame chỉ còn 8/118. Kết quả cho thấy cần kiểm thời gian ghép dữ liệu khi nhiều track mất khớp cùng lúc. Nếu chỉ nhìn số điểm trong hộp, rất dễ quy lỗi cho cảm biến.

Khi kiểm tra cả 5 sequence, chiều dài dự đoán v2 bằng khoảng 62% v1 ở 125/125 cặp class 3 cùng khớp, so với 0/5313 cặp thuộc các class khác (sai số tỉ số dưới 0,001). Nên kiểm hệ số chiều dài theo class trước khi đề xuất sửa nhãn. Phép so này không bao gồm các hộp bị bỏ sót.

AI hỗ trợ chạy evalkit và soạn hồ sơ. Qua Browser Use, AI đã xem trực tiếp BEV của 16/16 episode, gồm các frame trong đoạn và ít nhất một frame trước, một frame sau. Kết quả giữ nguyên 16 mã và bổ sung bằng chứng. BEV rút gọn có thể không hiện điểm dù hộp vẫn có điểm LiDAR. Phép thử dịch frame chỉ dùng để kiểm giả thuyết. Đề xuất xóa nhãn còn chờ nhóm xác nhận.
