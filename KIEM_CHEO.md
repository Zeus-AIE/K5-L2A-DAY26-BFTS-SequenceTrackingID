# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| Phase 1 | STT 2 (Phúc) → STT 3 (Phách) | 7 | Xe tại khoảng `(30.37, 0.26)`, bản Phách gán `Truck` | Phúc xác nhận hai người đã chốt xe là Bus, ngoài bộ 5 lớp, nên không gán; xem quyết định #10. | Đã chốt cách xử lý; chờ Phách sửa và xuất lại `nop_bai/p1/3.json`. Không sửa `goc/3.json`. |
| Phase 1 | STT 2 (Phúc) → STT 3 (Phách) | 7 | Các vật bất đồng giữa hai bản | Phúc xác nhận Phách đồng ý theo phương án của Phúc tại frame gối 7; xem quyết định #11. | Chờ bản xuất sau sửa để kiểm tra lại; chưa xác nhận dữ liệu đã khớp. |
| Phase 1 | STT 1 (Hòa) → STT 2 (Phúc) | 3 | Van tại khoảng `(38.27, 3.49)` | Chốt chiều dài 3,90 m theo bản STT 1. | Đã sửa trên CVAT; bản xuất `2.json` xác nhận L = 3,90 m. Giữ nguyên `goc/2.json`. |
| Phase 1 | STT 1 (Hòa) → STT 2 (Phúc) | 3–7 | Bốn Pedestrian có x âm, ngoài ảnh RGB theo đối chiếu của Phúc | Hòa yêu cầu rà F3; Phúc rà và bỏ bốn vật ngoài ảnh ở cả năm frame 3–7 theo guideline. | Đã sửa trên CVAT và xuất lại `2.json`: 15 cuboid/frame, tổng 75; không còn Pedestrian x âm. Bản gốc vẫn 95 khối. |
| Phase 1 (kiểm tra lại sau khi STT 2 sửa) | STT 2 ↔ STT 3 | 7 | Bốn Pedestrian có x âm trong bản Phách | Bản Phúc mới đã bỏ bốn vật ngoài ảnh RGB; bản Phách đã đồng thuận theo bản Phúc trước lần sửa này nên cần cập nhật lại F7. | Chờ STT 3 cập nhật và xuất lại; giữ nguyên `goc/3.json`. |
