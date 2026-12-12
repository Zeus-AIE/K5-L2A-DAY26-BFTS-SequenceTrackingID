# Biên bản kiểm chéo

Các dòng giữ lịch sử từng lần kiểm chéo. Các dòng “kiểm tra lại sau khi STT 2 sửa” cập nhật trạng thái mới sau khi Phúc bỏ vật ngoài ảnh RGB.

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
| Phase 1 | STT 5 → STT 1 | 0, 1 | `Car` | Thiếu nhãn `Car` ở frame 0 và frame 1 (cần kiểm tra lại xem xe ở làn xa gần (39.0, 3.4) đã vào trong vùng ≤ 40 m và ≥ 10 điểm chưa). | Chưa sửa |
| Phase 1 | STT 5 → STT 1 | 3 | `Car` tại (24.1, 6.2) | Góc yaw ở frame 0, 1, 2 là ±180°, sang frame 3 bị đổi thành 360° (0°), ngược đầu 180° dù xe đứng yên. | Chưa sửa |
| Phase 1 | STT 5 → STT 1 | 2, 3 | Xe tại (39.0, 3.4) / (38.2, 3.4) | Đang gán `Car` (3,94 × 1,90 × 1,91 m); cần đối chiếu lại ảnh camera xem có cùng chiếc `Van` đã chốt ở frame 7 tại (35, 3.6) để thống nhất lớp và kích thước. | Chưa sửa |
| Phase 1 | STT 5 → STT 1 | 0–3 | Toàn bộ `Car`, `Truck` và 36/44 `Pedestrian` | Thuộc tính `uncertain` đang đặt `có` hàng loạt kể cả với các vật rất gần và thấy rõ (`occlusion = 0`) như `Car` tại (16.1, 6.2) và `Truck` tại (26.2, 0.3). | Chưa sửa |
| Phase 1 | STT 2 (Phúc) → STT 3 (Phách) | 7 | Xe tại khoảng `(30.37, 0.26)`, bản Phách gán `Truck` | Phúc xác nhận hai người đã chốt xe là Bus, ngoài bộ 5 lớp, nên không gán; xem quyết định #10. | Đã xử lý trong bản STT 3 trên main; không sửa `goc/3.json`. |
| Phase 1 | STT 2 (Phúc) → STT 3 (Phách) | 7 | Các vật bất đồng giữa hai bản | Phúc xác nhận Phách đồng ý theo phương án của Phúc tại frame gối 7; xem quyết định #11. | STT 3 đã cập nhật theo bản Phúc ban đầu. Sau đó Phúc bỏ bốn vật ngoài ảnh ở F7; xem dòng kiểm tra lại phía dưới. |
| Phase 1 | STT 1 (Hòa) → STT 2 (Phúc) | 3 | Van tại khoảng `(38.27, 3.49)` | Chốt chiều dài 3,90 m theo bản STT 1. | Đã sửa trên CVAT; bản xuất `2.json` xác nhận L = 3,90 m. Giữ nguyên `goc/2.json`. |
| Phase 1 | STT 1 (Hòa) → STT 2 (Phúc) | 3–7 | Bốn Pedestrian có x âm, ngoài ảnh RGB theo đối chiếu của Phúc | Hòa yêu cầu rà F3; Phúc rà và bỏ bốn vật ngoài ảnh ở cả năm frame 3–7 theo guideline. | Đã sửa trên CVAT và xuất lại `2.json`: 15 cuboid/frame, tổng 75; không còn Pedestrian x âm. Bản gốc vẫn 95 khối. |
| Phase 1 (kiểm tra lại sau khi STT 2 sửa) | STT 2 ↔ STT 3 | 7 | Bốn `Pedestrian` có x âm và khối `Van` | Đã đồng bộ frame 7 với bản xuất mới nhất của Phúc theo quyết định #11 và #13. Đã bỏ bốn khối ngoài ảnh RGB và dùng kích thước `Van` của Phúc tại chính frame 7, dài khoảng 4,34 m. | Bản STT 3 và STT 2 khớp đủ 15 cuboid tại frame 7. Giữ nguyên `goc/3.json`. |
