# Báo cáo cá nhân · Day 28

- MSSV: 2A202603058
- Họ và tên: Trần Anh Văn
- Nhóm: HUANHOAHONG
- Vai trò V2: kiểm chứng, phân loại 16 episode; phản biện 5 episode của Minh; đề xuất sửa nhãn, diễn giải số liệu.

## Việc đã thực hiện

Hồ sơ nội bộ gồm 16 kết luận trong triage_final.json, số đo cho 5 episode phản biện trong PHAN_BIEN.md, 3 nhận định tổng hợp và một đề xuất xóa nhãn trùng tại một frame. Nhóm đã đưa đề xuất này vào [bảng sửa nhãn](../../ket-qua/fixes.csv).

Các phép kiểm đối chiếu nhãn với dự đoán v1 và v2, số điểm LiDAR và khoảng đứt dữ liệu ở các frame lân cận. Phương pháp và kết quả được lưu trong check_evidence.py, frame_checks.json và KIEM_BEV.md của gói nội bộ.

## Kiểm chứng và điều cần rút ra

Recall giảm từ 5683/6816 xuống 5438/6816, tương ứng 3,59 điểm phần trăm. IDSW tăng từ 49 lên 94. Class 5 chiếm 210/245 lượt khớp bị mất. Tỉ lệ này chưa xác định nguyên nhân. Các lát theo thời gian và khoảng đứt dữ liệu có thể chồng lấn. Phép đếm điểm trên BEV rút gọn cũng không thay thế số điểm LiDAR đầy đủ.

## Kiểm tra độ nhạy của IoU

Phép kiểm bổ sung đối chiếu hộp và thời điểm ghi nhận. Trong 132 cặp hộp class 3 có cùng tâm, hướng, chiều rộng và chiều cao ở 5 sequence, chiều dài v2 xấp xỉ 62% v1. Ở trường hợp kiểm sâu, chỉ thay chiều dài bằng giá trị v1 đã làm IoU với cùng nhãn tăng từ 0,495526 lên 0,706989. Kết quả củng cố giả thuyết lỗi hình học ở v2. Chưa có nhãn chuẩn để xác định chiều dài thật nên không đề xuất sửa kích thước nhãn.

[Khai báo sử dụng AI](../../AI_DISCLOSURE.md)
