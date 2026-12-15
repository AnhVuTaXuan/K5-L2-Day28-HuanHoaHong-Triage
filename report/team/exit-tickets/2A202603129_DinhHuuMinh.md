# Exit ticket — Đinh Hữu Minh, nhóm HUANHOAHONG

MSSV 2A202603129 · Lab Day 28

## 1. Làm sao phân biệt lỗi nhãn với lỗi mô hình khi cả hai đều gây miss?

Em sẽ đo khoảng cách từ tâm nhãn đến tâm cụm điểm LiDAR của cùng vật qua các frame liền kề, sau khi bù chuyển động xe thu. Nếu cụm điểm di chuyển đều mà tâm nhãn đột ngột lệch xa rồi trở lại, em nghi nhãn bị đặt sai. Nếu nhãn vẫn bám cụm điểm, v1 khớp còn v2 trượt trên cùng frame, em nghi lỗi ở v2. Khi không đủ điểm để xác định cụm, em chưa kết luận nhãn sai.

## 2. Vì sao đếm theo episode thay vì theo từng frame lỗi?

Một sự cố kéo dài có thể tạo ra nhiều frame lỗi liên tiếp. Trong 16 episode em phụ trách, có 6 episode đổi ID, mỗi episode chỉ xảy ra ở 1 frame. Trong khi đó, 2 episode miss nghi do lệch đồng bộ kéo dài 3 và 8 frame trên hai track. Nếu đếm theo episode, đổi ID nhiều hơn (6 so với 2). Nếu đếm lượt lỗi theo từng track ở từng frame, miss lại nhiều hơn (11 so với 6). Em dùng episode để so số đợt lỗi và dùng lượt lỗi theo frame để đo mức kéo dài. Hai đoạn miss có thời gian chồng nhau nên 11 lượt không phải 11 thời điểm riêng biệt.

## 3. Kết luận nào của nhóm còn cần kiểm chứng?

Em chưa chắc nhãn và dự đoán trong đoạn 9 frame của sequence_03 thực sự lệch nhau đúng một frame. Khi giữ ngưỡng IoU BEV ở 0,3, số cặp khớp tăng từ 9/118 lên 109/118 nếu ghép nhãn với dự đoán ở frame kế tiếp. Dịch hai frame chỉ còn 8/118. Để kiểm chứng, em sẽ đối chiếu thời điểm thu LiDAR với thời điểm gán nhãn và dự đoán, rồi lặp lại phép thử trên các đoạn ngay trước và sau. Nếu độ lệch thời gian bằng một chu kỳ quét và chỉ đoạn nghi vấn cải thiện rõ khi dịch một frame, em sẽ tin hơn vào giả thuyết lỗi đồng bộ.

[Khai báo sử dụng AI](../../../AI_DISCLOSURE.md)
