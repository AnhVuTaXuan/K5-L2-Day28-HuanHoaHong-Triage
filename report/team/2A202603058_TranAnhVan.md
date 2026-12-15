# Báo cáo cá nhân · Day 28

- MSSV: 2A202603058
- Họ và tên: Trần Anh Văn
- Nhóm: HUANHOAHONG
- Vai trò V2: kiểm chứng, phân loại 16 episode; phản biện 5 episode của Minh; đề xuất sửa nhãn, diễn giải số liệu.

## Việc đã thực hiện

AI hỗ trợ đọc gói V2, giữ danh sách sở hữu và mẫu 40; tạo local/day28-v2/van/triage_final.json gồm 16 kết luận có số đo, giả thuyết đối lập và giới hạn. Đối chiếu labels/predictions v1/v2, support và ego gap ở frame lân cận, giải mã điểm BEV XY để đếm trong hộp; lưu phương pháp và kết quả trong check_evidence.py, frame_checks.json. AI đã xem BEV tĩnh dựng trực tiếp từ các tệp điểm/hộp cho đủ16 episode và các frame lân cận; xem KIEM_BEV.md. Không mở được trang HTML do giới hạn trình duyệt. Chưa nhận draft Minh hoặc thống nhất review. PHAN_BIEN.md mới là kiểm độc lập 5 mục đúng phân công. fixes_proposed.csv đề xuất1 thao tác xóa nhãn trùng tại một frame, chưa áp dụng; Vũ rà hộp3D và hợp nhất cuối. NHAN_DINH.md có 3 phát hiện tổng hợp. Hồ sơ chi tiết chỉ bàn giao nội bộ.

## Kiểm chứng và điều cần rút ra

Từ bảng nhóm, recall giảm 5683/6816→5438/6816, tức 3.59 điểm phần trăm theo số chưa làm tròn; IDSW tăng 49→94. Class 5 giảm ròng 210/245 TP toàn bộ, nhưng đây là phân rã số học, chưa xác định nguyên nhân. Các lát thời gian/gap chồng lấn và có thành phần khác nhau, không tự chứng minh quan hệ nhân quả. Phép đếm BEV XY dùng dữ liệu hiển thị rút gọn, không thay thế số support đầy đủ.

Đây là bản do AI hỗ trợ soạn từ phép kiểm thực tế của AI. Văn cần tự đọc, kiểm các điểm còn mở và bổ sung điều bản thân đã học; không tự nhận các quan sát BEV do AI thực hiện là mình đã kiểm; phần review Minh và exit ticket cá nhân vẫn chờ.

## Hoàn thiện phần kiểm chứng

AI đã kiểm sâu episode còn ít bằng chứng bằng đối chiếu hộp, timestamp và phép thử độ nhạy IoU. Trên132 cặp hộp class3 ở5 sequence có cùng tâm/hướng/rộng/cao, chiều dài v2 xấp xỉ62% v1. Phép thử độ nhạy trên cùng nhãn củng cố vai trò của thay đổi chiều dài; số liệu từng hộp giữ trong hồ sơ nội bộ. Kết luận MDL cho sai khác hình học v2 có căn cứ mạnh hơn; chưa có nhãn chuẩn để khẳng định chiều dài thật. Không thêm thao tác sửa nhãn từ kết quả này.

Phần sở hữu16 episode, nhận định,1 đề xuất sửa nhãn và hồ sơ kiểm chứng đã hoàn thiện để nhóm rà. Phản biện5 episode vẫn chờ draft Minh theo yêu cầu. Exit ticket có bản trả lời AI hỗ trợ, Văn tự xác nhận nội dung trước khi dùng; chưa ghi nhận việc người học đã kiểm bằng mắt hoặc nộp LMS.
