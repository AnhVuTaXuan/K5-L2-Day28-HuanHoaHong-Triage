# Tái lập số liệu — HUANHOAHONG

Tự động tính từ gói đã phát bằng evalkit nguyên bản. IoU 0.3, greedy, không xét class; gộp tử/mẫu trước chia. Chưa có sửa nhãn.

Lệnh chạy: python tools/day28_team.py prepare
Lệnh đối chiếu: python -m evalkit --metrics all [--v1]

| Bản | Chỉ số | Công bố | Đo | Chênh lệch |
|---|---|---|---|---|
| v1 | recall | 83.4% | 83.38% (5683/6816) | -0.02 pp |
| v1 | precision | 96.8% | 96.83% (5683/5869) | +0.03 pp |
| v1 | idsw | 49 | 49 | 0 |
| v1 | frag | 207 | 207 | 0 |
| v2 | recall | 79.8% | 79.78% (5438/6816) | -0.02 pp |
| v2 | precision | 95.9% | 95.86% (5438/5673) | -0.04 pp |
| v2 | idsw | 94 | 94 | 0 |
| v2 | frag | 225 | 225 | 0 |

## Theo sequence v1

| Sequence | GT | Pred | TP | Recall | Precision | IDSW | Frag |
|---|---|---|---|---|---|---|---|
| sequence_01 | 1662 | 1450 | 1431 | 86.10% (1431/1662) | 98.69% (1431/1450) | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91.47% (987/1079) | 100.00% (987/987) | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75.24% (869/1155) | 86.38% (869/1006) | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78.06% (1110/1422) | 98.67% (1110/1125) | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85.85% (1286/1498) | 98.85% (1286/1301) | 9 | 41 |

## Theo sequence v2

| Sequence | GT | Pred | TP | Recall | Precision | IDSW | Frag |
|---|---|---|---|---|---|---|---|
| sequence_01 | 1662 | 1378 | 1350 | 81.23% (1350/1662) | 97.97% (1350/1378) | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86.28% (931/1079) | 98.94% (931/941) | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71.43% (825/1155) | 85.14% (825/969) | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75.32% (1071/1422) | 97.45% (1071/1099) | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84.18% (1261/1498) | 98.06% (1261/1286) | 16 | 43 |

## Kiểm giao thức

| Bản | Giao thức | Recall | IDSW | Frag |
|---|---|---|---|---|
| v1 | IoU 0.3 | 83.38% (5683/6816) | 49 | 207 |
| v1 | IoU 0.5 | 82.13% (5598/6816) | 48 | 221 |
| v1 | IoU 0.3; consecutive IDSW | 83.38% (5683/6816) | 27 | 207 |
| v2 | IoU 0.3 | 79.78% (5438/6816) | 94 | 225 |
| v2 | IoU 0.5 | 78.62% (5359/6816) | 92 | 233 |
| v2 | IoU 0.3; consecutive IDSW | 79.78% (5438/6816) | 51 | 225 |

IDSW mặc định: đổi pred ID giữa hai lần khớp của cùng track; tùy chọn consecutive chỉ xét lần khớp liền frame. Frag: số đoạn dòng nhãn khớp liên tiếp trừ một, cộng theo track. Chênh lệch công bố cần được giải thích từ phép thử; không sửa số để khớp.

## Kết luận tái lập

Tất cả tỷ lệ đo khớp số công bố khi làm tròn một chữ số thập phân; IDSW/Frag khớp tuyệt đối. Không có chênh lệch chưa giải thích ở giao thức mặc định. Recall giảm 245/6816 = 3.59 điểm phần trăm. Ở IoU 0.5 mức giảm là 239/6816 = 3.51 điểm phần trăm, nên dấu suy giảm không đổi. Đổi cách đếm IDSW thành liền frame cho 27→51 thay vì 49→94: phải ghi giao thức, không trộn hai định nghĩa.
