# Exit ticket — Trần Anh Văn, nhóm HUANHOAHONG

Bản trả lời có AI hỗ trợ từ dữ liệu thực hành đã kiểm. Chưa ghi nhận người học tự kiểm hoặc nộp; Văn cần đọc và xác nhận trước khi sử dụng.

1. **Phép đo phân biệt nhãn với mô hình khi cùng có miss:** kiểm vị trí hộp so với cụm điểm LiDAR qua frame trước/trong/sau, bù ego khi T hợp lệ, đối chiếu cả v1/v2 trên cùng vật. Nếu cụm điểm bám vật nhưng nhãn lệch, nghi LBL; nếu nhãn bao cụm điểm mà v2 mất còn v1 vẫn khớp, nghi MDL. Nếu cả vùng mất điểm ở hai bản, cần xét SNS/PRC. Đếm điểm đơn lẻ hoặc việc nhãn khớp prediction không chứng minh nhãn đúng/sai; điểm hiển thị bị giới hạn miền còn có thể cho0 dù support gốc khác0.

2. **Vì sao dùng episode:** các frame lỗi liên tiếp trên cùng track thường là một sự kiện kéo dài, nên đếm frame làm sự kiện dài chi phối số trường hợp. Ví dụ minh họa giả định: một sự kiện dài15 frame và một sự kiện dài5 frame; đếm frame cho3:1, đếm episode cho1:1. Đây là khác biệt đơn vị phân tích nguyên nhân; recall vẫn cần tử/mẫu số các hộp theo frame, không thay bằng số episode.

3. **Kết luận còn chưa chắc:** sự giảm recall mạnh ở class5 chưa được chứng minh do một nguyên nhân duy nhất. Class5 giảm ròng210 TP trong tổng245 TP giảm, nhưng đó là phân rã số học theo nhãn, chưa phải210 lỗi MDL. Để chắc hơn cần so cùng track còn điểm, rà nhãn/timestamp, phân tầng class×khoảng cách và kiểm ảnh hưởng ngưỡng score bằng cùng giao thức hai bản. Ngay cả khi thấy132 cặp class3 bị thu ngắn có hệ thống, cũng chỉ xác định sai khác đầu ra, chưa biết cơ chế mạng hoặc hậu xử lý bên trong.
