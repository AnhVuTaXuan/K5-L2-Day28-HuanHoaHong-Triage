# Exit ticket — Tạ Xuân Anh Vũ, nhóm HUANHOAHONG

MSSV 2A202603173 · Lab Day 28

*Bản nháp do AI soạn từ báo cáo cá nhân và số liệu của nhóm, chờ Vũ xác nhận.*

## 1. Phân biệt lỗi nhãn với lỗi mô hình khi có miss

Em sẽ đo IoU giữa hộp nhãn và vùng bao cụm điểm LiDAR của vật trên mặt phẳng BEV, rồi so với các frame lân cận. Nếu cụm điểm vẫn liên tục nhưng IoU với nhãn giảm đột ngột đúng lúc miss, em nghi nhãn bị lệch. Nếu IoU ổn định và chỉ v2 trượt, em nghi mô hình. Trong phần em phụ trách có một đợt class 5 mà v1 khớp cả 4 frame còn v2 bỏ cả 4, dù mỗi hộp có ít nhất 50 điểm. Đây là trường hợp nên kiểm tra theo cách này.

## 2. Vì sao dùng episode thay cho từng frame lỗi?

Hai đợt bỏ sót trong phần em phụ trách kéo dài 4 và 3 frame. Đợt thứ nhất nghi do mô hình, đợt thứ hai nghi do cảm biến. Nếu tính theo frame thì mô hình chiếm 4/7 lượt lỗi và có vẻ thường gặp hơn. Nếu tính theo episode thì mỗi nguyên nhân chỉ xuất hiện 1 lần trong 2 đợt. Em sẽ dùng episode để so tần suất sự cố và giữ số frame để đánh giá độ kéo dài.

## 3. Kết luận nào cần kiểm chứng thêm?

Trong 125/125 cặp class 3 cùng khớp với nhãn, chiều dài v2 xấp xỉ 62% v1. Em chưa chắc sai lệch xuất hiện ở bước giải mã hay hậu xử lý. Em sẽ chạy cùng đầu vào qua hai phiên bản, ghi chiều dài ngay sau giải mã và sau từng bước hậu xử lý, rồi so tỉ số v2/v1 trên cùng vật ở mỗi bước. Nếu tỉ số gần 1 sau giải mã nhưng giảm xuống 0,62 sau một bước cụ thể, em sẽ kiểm tra hệ số và đơn vị ở bước đó trước.
