# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| Phase 1 (đối chiếu bản xuất) | STT 2 ↔ STT 3 | 7 | 6 `Pedestrian` chỉ thấy trong bản STT 2 | Rà lại trên CVAT tại các tâm XY xấp xỉ (21.4, −9.3), (22.7, 8.0), (22.7, 8.7), (33.8, −5.2), (34.0, −4.6), (33.7, −3.8). | Đã áp dụng bản STT 2 trong task CVAT #64 và bản nộp STT 3 |
| Phase 1 (đối chiếu bản xuất) | STT 2 ↔ STT 3 | 7 | `Truck` tại (30.4, 0.3) | Chỉ thấy khối này trong bản STT 3. | Đã áp dụng bản STT 2 trong task CVAT #64 và bản nộp STT 3 |
| Phase 1 (đối chiếu bản xuất) | STT 2 ↔ STT 3 | 7 | Xe tại (35, 3.6) | STT 2 gán `Van`, STT 3 gán `Car`. Chiều dài theo bản xuất là 4,92 m và 4,06 m, lệch 17,4%. | Đã áp dụng bản STT 2 trong task CVAT #64 và bản nộp STT 3 |
| Phase 1 (đối chiếu bản xuất) | STT 2 ↔ STT 3 | 7 | `Car` tại (15.7, 6.1) | Chiều rộng lệch 16,5% (1,90 m và 1,59 m). | Đã áp dụng bản STT 2 trong task CVAT #64 và bản nộp STT 3 |
| Phase 1 (đối chiếu bản xuất) | STT 2 ↔ STT 3 | 7 | `Cyclist` tại (22.3, 4.1) | Chiều dài lệch 32,5% (2,11 m và 1,43 m), góc yaw lệch 23,8°. | Đã áp dụng bản STT 2 trong task CVAT #64 và bản nộp STT 3 |
| Phase 1 (đối chiếu bản xuất) | STT 2 ↔ STT 3 | 7 | 4 `Pedestrian` tại x ≈ −19 m và −9 m | Góc yaw lệch khoảng 162–180° ở 4 cặp. Cặp gần (−9.0, −4.7) còn lệch chiều rộng 28,4%. | Đã áp dụng bản STT 2 trong task CVAT #64 và bản nộp STT 3 |
| Phase 1 (đối chiếu bản xuất) | STT 2 ↔ STT 3 | 7 | 3 `Pedestrian` gần (13.7, −8.3), (14.1, −6.1), (14.4, −5.0) | Kích thước lệch trên 15% ở ít nhất một trục mỗi cặp. Mức lệch lớn nhất theo từng cặp lần lượt là 30,9%, 21,1% và 28,4%. | Đã áp dụng bản STT 2 trong task CVAT #64 và bản nộp STT 3 |
| Phase 1 (rà bổ sung) | STT 2 → STT 3 | 11 | `Cyclist` gần (19.5, 3.7) | Khối cũ chứa 3 điểm LiDAR. Đã căn lại tâm và chỉnh chiều dài, chiều rộng thành 1,80 m và 0,70 m. Phép đếm trong khối mới cho 33 điểm. | Đã cập nhật bản nộp STT 3 và kiểm tra trong task CVAT #65 |
