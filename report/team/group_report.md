# Báo cáo nhóm HUANHOAHONG — Day 28
**Thành viên:** Tạ Xuân Anh Vũ (`2A202603173`, nhóm trưởng), Trần Anh Văn (`2A202603058`), Đinh Hữu Minh (`2A202603129`).

**Kết luận:** Recall v2 giảm `3.59` điểm phần trăm (`83.38% → 79.78%`) và IDSW tăng `49 → 94`. Nhóm đề xuất **Hold** phát hành v2 cho đến khi đội mô hình kiểm tra suy giảm detector class 5, lỗi co chiều dài class 3 (`0.62×`) và association tracker, đồng thời rà lỗi nhãn trùng/đổi ID và đồng bộ frame.

| Chỉ số (IoU BEV 0.3, greedy) | v1 | v2 | Chênh lệch |
| --- | --- | --- | --- |
| Recall | `5683/6816 = 83.38%` | `5438/6816 = 79.78%` | `-3.59` điểm |
| Precision | `5683/5869 = 96.83%` | `5438/5673 = 95.86%` | `-0.97` điểm |
| IDSW / Frag | `49 / 207` | `94 / 225` | `+45 / +18` |

*Khớp số công bố sau làm tròn; thử IoU 0.5 vẫn giảm recall `3.51` điểm (`5598/6816 → 5359/6816`).*

**Phát hiện chính theo lát cắt & kiểm chứng**
- **Class 5:** Recall giảm `441/522 → 231/522` (`-40.23` điểm), chứa `210/245` TP mất khi so cùng hộp/frame (`85.71%`). Đây là phân rã theo class, không phải tỷ lệ nguyên nhân mô hình.
- **Lát theo số điểm:** `<8` điểm thấp ở cả hai bản (`73/888 → 71/888`); `≥8` điểm giảm `4.10` điểm (`5610/5928 → 5367/5928`).
- **Recall trọng số (độ nhạy hậu kiểm):** Với `w=(1,1,1,2,2)` (ưu tiên class 4–5 theo ví dụ guide, chưa phải tiêu chí release chính thức), recall giảm `5.42` điểm (`7231/8658 = 83.52% → 6762/8658 = 78.10%`); IDSW báo riêng.
- **Phân loại mẫu 40 episode (`HUANHOAHONG`, 40/40 có số, đã phản biện chéo 15/15 ID):** `MDL 21` (52.5%), `SNS 9` (22.5%), `LBL 7` (17.5%), `PRC 3` (7.5%). Trong đó: `size` 7/7 `MDL` (v2 co chiều dài class 3 còn `~0.620×` v1 trên `125/125` cặp khớp); `id` gồm `6 MDL, 5 LBL, 3 SNS`; `yaw` 2/2 `MDL` (đảo `~180°`); `cls` 1/1 `LBL`; `miss` gồm `6 SNS, 4 MDL, 2 PRC`; `fp` gồm `2 MDL, 1 LBL, 1 PRC` (phát hiện dấu lệch `1` frame ở `sequence_03` đoạn f22–30: dịch `t→t+1` tăng cặp khớp `9/118 → 109/118`). Lưu ý: mẫu 40 ưu tiên theo loại lỗi nên không suy trực tiếp thành tỷ lệ đóng góp giảm recall toàn tập.

**Đề xuất sửa nhãn (`ket-qua/fixes.csv`, 2/30 dòng, đã kiểm `hợp lệ` trên UI)**
- **Dòng 2 (`delete_label,sequence_05,1459,33,33,,` — `05-cls-L1459-33`, Minh đề xuất):** Xóa nhãn trùng `L1459` tại f33, giữ `L1447` (31–35). Hai hộp có `IoU BEV = 0.9953`, tâm cách `0.005 m` (xy) / `0.03 m` (z), cùng `62` điểm support.
- **Dòng 3 (`delete_label,sequence_03,1144,7,7,,` — `03-id-P20032-7`, Văn đề xuất):** Xóa nhãn trùng `L1144` chỉ xuất hiện tại f7, giữ `L1112` (f5–10). Hai tâm cách `0.034 m` (`z` chênh `0.009 m`), gây nhảy khớp greedy ở f7 rồi quay lại `L1112` ở f8.
- *Các ứng viên không sửa:* Không co nhãn theo v2; không xóa nhãn chỉ vì 0 điểm; không gộp/xóa cặp nhãn tráo ID (`1423/1427`, `1324/1329`) hoặc nhãn chồng tách ở frame sau (`1385/1404`) khi chưa đủ căn cứ 3D; không thêm nhãn vì ngoài 6 thao tác cho phép. Chưa báo mức cải thiện trước khi coach chấm.
