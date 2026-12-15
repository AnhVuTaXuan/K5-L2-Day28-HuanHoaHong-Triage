# Exit ticket — Trần Anh Văn, nhóm HUANHOAHONG

MSSV 2A202603058 · Lab Day 28

*Bản nháp có AI hỗ trợ, đã đối chiếu với kết quả nhóm. Văn cần xác nhận trước khi gửi.*

## 1. Phân biệt lỗi nhãn với lỗi mô hình khi có miss

Em sẽ đo tỉ lệ điểm của cụm LiDAR thuộc vật nằm trong hộp nhãn ở các frame trước, trong và sau lần miss. Em dùng cùng một cách xác định cụm điểm độc lập với nhãn và bù chuyển động xe thu khi có đủ dữ liệu. Nếu cụm vẫn rõ nhưng tỉ lệ này đột ngột giảm khi nhãn lệch khỏi vật, em nghi lỗi nhãn. Nếu tỉ lệ vẫn cao và v1 khớp trong khi v2 trượt, em nghi lỗi mô hình. Nếu cả vùng mất điểm, em cần kiểm tra cảm biến hoặc đồng bộ trước.

## 2. Khi nào đếm theo frame làm thay đổi kết luận?

Trong 16 episode em phụ trách, lỗi kích thước và bỏ sót có cùng số đợt, mỗi loại 3 episode. Nhưng số frame lỗi của ba đợt kích thước là 4 + 10 + 1 = 15, còn ba đợt bỏ sót là 7 + 5 + 15 = 27. Nếu đếm theo lượt lỗi trên từng track và frame, bỏ sót nhiều gấp 1,8 lần. Đếm theo episode giúp em so số đợt cần điều tra mà không để một đợt dài lấn át các đợt ngắn.

## 3. Điều gì còn chưa chắc và cần đo thêm?

Class 5 chiếm 210 trong 245 lượt khớp bị mất khi chuyển sang v2. Em chưa chắc cả 210 trường hợp đều do bộ phát hiện. Em sẽ so trên cùng hộp và frame, chia theo khoảng cách và số điểm LiDAR, rồi đo lại recall khi thay đổi ngưỡng tin cậy giống nhau ở hai phiên bản. Nếu chênh lệch vẫn lớn ở những nhóm đủ điểm, nhãn ổn định và thời gian đồng bộ, giả thuyết bộ phát hiện v2 yếu hơn ở class 5 sẽ có thêm căn cứ.
