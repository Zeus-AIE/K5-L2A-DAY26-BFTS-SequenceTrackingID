# Kiểm tra sơ bộ Phase 1 — Phách và frame gối 7

Nguồn: `origin/main` commit `4de841080c68d47af2d2648b39f21d108c763602`; file `nop_bai/p1/3.json`. Đối chiếu với bản Phúc `nop_bai/p1/2.json` đã xuất trước kiểm chéo.

Báo cáo giữ số liệu kiểm tra trước sửa để đối chiếu. Theo xác nhận của Phúc ngày 12/12/2026, Phách đã đồng ý theo phương án của Phúc tại frame 7; xe tại (30.37, 0.26) được xác nhận là Bus, ngoài bộ 5 lớp nên không gán. Chưa kiểm tra bản xuất sau sửa của Phách.

Bản tham chiếu: [nhãn Phase 1 của Phúc — 2.json](../../nop_bai/p1/2.json). Phách tự sửa trên CVAT rồi xuất lại `nop_bai/p1/3.json`; giữ nguyên `nop_bai/p1/goc/3.json`.



## Kiểm tra lại bản cuối của Phúc

Phúc đã sửa và lưu trên CVAT, xuất lại `nop_bai/p1/2.json`. Bản mới có 75 cuboid Shape, 15 khối/frame 3–7. Đối chiếu bản STT 1 và STT 3 mới nhất trên repo bằng `tools/ghep.py`: **0 dòng bất đồng ở F3 (STT 1–2), 0 dòng bất đồng ở F7 (STT 2–3)**. Ngưỡng đối chiếu của công cụ: tâm XY cách tối đa 2 m để ghép cặp, kích thước lệch quá 15%, yaw lệch quá 15°, khác lớp hoặc vật chỉ có ở một bản. Kết quả này xác nhận không còn bất đồng theo công cụ ở hai frame gối, không chứng nhận mọi khối đều chính xác trên ảnh và point cloud.

Pedestrian gần (21.57, 8.57) ở F3 đã có W = 0,576 m. Bản gốc `goc/2.json` không thay đổi. Các phần bên dưới giữ lịch sử những lần kiểm tra trước.

## Cập nhật sau kiểm chéo của Hòa — 12/12/2026

- Phúc đã sửa trên CVAT và xuất lại `nop_bai/p1/2.json`: **75 cuboid, mỗi frame 3–7 có 15 khối**; không có Track, gid để trống.
- Đã bỏ bốn Pedestrian có x âm ở mỗi frame 3–7 vì ngoài ảnh RGB theo đối chiếu và xác nhận của Phúc. Tổng cộng giảm 20 khối so với bản gốc 95 khối.
- Van F3 dài đúng **3,90 m**. Van F7 dài khoảng **4,34 m** theo bản Phúc đã chỉnh dựa trên quan sát; không tự áp 3,90 m cho F7.
- `nop_bai/p1/goc/2.json` giữ nguyên bản xuất trước kiểm chéo, SHA256 `44f6f1f353da0d8b59fbbfa5e2691ff6bfb956d6cd43e83240c4012d8d40bb72`.
- Phách cần lấy lại bản `2.json` mới để bỏ bốn Pedestrian ngoài ảnh ở F7. Các số liệu 19 khối và 21 dòng bất đồng bên dưới là lịch sử kiểm tra **trước sửa**, không phải trạng thái mới nhất.
- Theo phản hồi Hòa do Phúc cung cấp, Hòa đã bỏ Truck gán cho Bus ở F0–F3. Chờ bản xuất mới của Hòa để kiểm lại chỗ nối F3.

## Cấu trúc và phạm vi (bản Phách ban đầu)

- 42 cuboid Shape, không có Track; đúng frame 7–11: 14 / 10 / 6 / 6 / 6 khối.
- 42/42 khối có tọa độ hữu hạn, kích thước dương và tâm trong bán kính 40 m; gid đều để trống.
- CVAT lưu 16 giá trị trong points; kiểm tra dùng 9 giá trị đầu (tâm, góc, kích thước), không coi các giá trị mở rộng là lỗi.
- Các lớp: Pedestrian 17, Car 15, Cyclist 5, Truck 5.
- Thuộc tính: occlusion=0 ở 42/42; truncated=không ở 42/42; uncertain=có ở 17/42. Cần tự đối chiếu ảnh để xác nhận từng vật.

## Ca cần kiểm tra trong phần Phách

- Cyclist F11 tại (19.503, 3.686), khoảng cách tâm 19.85 m: chỉ có 3 điểm LiDAR nằm trong cuboid hiện tại. Cần xem lại vị trí/độ khít và số điểm thực sự thuộc vật; con số trong khối không đủ để kết luận vật chỉ có 3 điểm hoặc phải xóa khối.
- Phép đếm dùng dữ liệu PCD gốc và cuboid xoay theo Euler Rz·Ry·Rx. 41/42 khối còn lại có ít nhất 10 điểm bên trong.

## Frame gối 7

Ghép cặp theo tools/ghep.py: tâm XY cách tối đa 2 m, ghép gần nhất một-một. Đây là ghép hình học sơ bộ, cần xác nhận là cùng vật.

- Phúc 19 khối; Phách 14 khối; ghép được 13 cặp.
- 21 dòng bất đồng: 6 chỉ Phúc gán, 1 chỉ Phách gán, 8 lệch kích thước >15%, 5 lệch yaw >15°, 1 khác lớp. Một vật có thể có nhiều dòng bất đồng.

| Vị trí tâm XY theo Phúc (m) | Lớp Phúc / Phách | Lệch yaw | Lệch kích thước lớn nhất |
|---|---|---:|---:|
| (14.46, -5.05) | Pedestrian / Pedestrian | 0.0° | 39.7% |
| (14.08, -6.03) | Pedestrian / Pedestrian | 0.0° | 26.7% |
| (-9.25, -5.47) | Pedestrian / Pedestrian | 180.0° | 13.7% |
| (13.69, -8.33) | Pedestrian / Pedestrian | 0.0° | 44.6% |
| (-19.22, -5.02) | Pedestrian / Pedestrian | 162.0° | 8.4% |
| (15.61, 6.09) | Car / Car | 0.4° | 19.8% |
| (-9.04, -4.75) | Pedestrian / Pedestrian | 180.0° | 39.7% |
| (22.40, 4.15) | Cyclist / Cyclist | 23.8° | 48.1% |
| (-19.13, -4.33) | Pedestrian / Pedestrian | 180.0° | 15.6% |
| (35.09, 3.56) | Van / Car | 1.5° | 21.0% |

Chỉ Phúc gán (chưa kết luận Phách thiếu):
- Pedestrian tại (21.42, -9.25).
- Pedestrian tại (22.73, 7.99).
- Pedestrian tại (22.67, 8.66).
- Pedestrian tại (33.78, -5.20).
- Pedestrian tại (33.99, -4.55).
- Pedestrian tại (33.65, -3.81).

Chỉ Phách gán (chưa kết luận Phúc thiếu):
- Truck tại (30.37, 0.26).

## Thứ tự xử lý đề nghị

1. Bỏ khối đang gán Truck tại (30.37, 0.26) ở F7 theo kết luận Bus không thuộc bộ lớp. Đối chiếu sáu Pedestrian chỉ Phúc gán theo bản tham chiếu đã thống nhất.
2. Tại F7, đối chiếu xe khoảng (35, 3.6) với lớp Van trong bản Phúc theo phương án hai bạn đã thống nhất.
3. Kiểm lại năm cặp lệch hướng, đặc biệt bốn Pedestrian lệch 162–180°.
4. Đối chiếu tám cặp lệch kích thước và Cyclist F11.
5. Chủ khúc tự sửa trên CVAT, xuất lại bản làm việc; giữ nguyên goc/. Chỉ ghi quyết định đã thống nhất vào QUYET_DINH.md.

Các số liệu trên mô tả bản Phách ở commit nguồn, không có nghĩa là tệp sau sửa vẫn còn các bất đồng này. Cần chạy kiểm tra lại khi có bản xuất mới.
