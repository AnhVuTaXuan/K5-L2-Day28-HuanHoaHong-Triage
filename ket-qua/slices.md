# Cắt lát — HUANHOAHONG

Cùng bộ nhãn/lọc cho v1 và v2, matched = lab_match >= 0. Khoảng cách tính từ tâm BEV. Số điểm từ support[src=label,frame,id]. Chia ba đoạn theo n_frames, với gói 60 frame tương ứng 0–19/20–39/40–59. Gần gap ở đây là ±2 frame quanh ego.T=null, bỏ frame 0; khác định nghĩa near_gap của episode, không đánh đồng hai cờ. Mẫu số 0 ghi N/A; dưới 30 ghi ít mẫu.

| Lát | v1 | v2 | Δ pp | Cảnh báo |
|---|---|---|---|---|
| distance [0,10)m | 92.31% (492/533) | 91.18% (486/533) | -1.13 |  |
| distance [10,30)m | 86.89% (2121/2441) | 79.89% (1950/2441) | -7.01 |  |
| distance >=30m | 79.91% (3070/3842) | 78.14% (3002/3842) | -1.77 |  |
| points <8 | 8.22% (73/888) | 8.00% (71/888) | -0.23 |  |
| points >=8 | 94.64% (5610/5928) | 90.54% (5367/5928) | -4.10 |  |
| points missing | N/A (0/0) | N/A (0/0) | N/A | ít mẫu |
| time first third | 88.00% (2427/2758) | 83.76% (2310/2758) | -4.24 |  |
| time middle third | 83.16% (1808/2174) | 79.21% (1722/2174) | -3.96 |  |
| time last third | 76.86% (1448/1884) | 74.63% (1406/1884) | -2.23 |  |
| gap +/-2 frames | 88.46% (1127/1274) | 84.77% (1080/1274) | -3.69 |  |
| outside gap +/-2 | 82.21% (4556/5542) | 78.64% (4358/5542) | -3.57 |  |
| class 1 | 82.84% (3808/4597) | 82.38% (3787/4597) | -0.46 |  |
| class 2 | 90.99% (202/222) | 90.99% (202/222) | +0.00 |  |
| class 3 | 80.65% (125/155) | 80.65% (125/155) | +0.00 |  |
| class 4 | 83.86% (1107/1320) | 82.80% (1093/1320) | -1.06 |  |
| class 5 | 84.48% (441/522) | 44.25% (231/522) | -40.23 |  |

Trong các lát đã tính, chênh lệch thấp nhất: class 5 (-40.23 điểm phần trăm). Các lát chồng lấn, không cộng số lượng giữa các lát. Đây là mô tả, không chứng minh nguyên nhân.

Bảng theo frame ở local/day28-v2/frame_counts.csv có số nhãn/TP/FN và cờ gap, để kiểm việc nhiều track lỗi đồng thời. Cần xem episode và BEV trước kết luận nguyên nhân.

## Phân tích thời gian và đối chiếu cùng hộp

| Sequence | Số track FN đồng thời lớn nhất (v2) | Frame |
|---|---|---|
| sequence_01 | 16 | 48 |
| sequence_02 | 10 | 10 |
| sequence_03 | 33 | 22 |
| sequence_04 | 31 | 23 |
| sequence_05 | 22 | 45 |

Các đoạn đầu/giữa/cuối có Δ recall lần lượt -4.24/-3.96/-2.23 điểm phần trăm. Vùng ±2 frame quanh gap giảm 3.69 điểm, ngoài vùng giảm 3.57 điểm; chênh lệch này chỉ 0.12 điểm, không đủ quy suy giảm chung cho gap. Recall tuyệt đối vùng gap còn cao hơn vùng ngoài do thành phần mẫu khác nhau.

So cùng hộp nhãn/frame: v2 mất 245 TP từng khớp ở v1, không có TP mới; 1133 hộp đều miss ở hai bản. Class 5 chứa 210/245 = 85.71% số TP mất, nhưng đây là phân rã theo class, không phải tỷ lệ nguyên nhân MDL. Mọi lát chồng lấn phải được diễn giải riêng.

Lát <8 điểm có recall thấp ở cả hai bản (73/888 và 71/888), cần tách chất lượng cảm biến/nhãn khỏi suy giảm riêng v2. Lát ≥8 điểm vẫn giảm 4.10 điểm phần trăm; không thể giải thích toàn bộ suy giảm bằng ít điểm.
