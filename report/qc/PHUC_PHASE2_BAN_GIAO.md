# Bàn giao Phase 2 — Phúc (STT 2)

## Bản xuất trước kiểm chéo

- Task CVAT local: P2 #51, job #50; phần phụ trách frame 3–7.
- Phúc xác nhận đã tự tua kiểm tra vật và Track trước khi yêu cầu xuất/bàn giao.
- `nop_bai/p2/2.json` và `nop_bai/p2/goc/2.json` được chép nguyên từ cùng `annotations.json` của Backup Task; hai bản giống hệt khi xuất.
- Có 15 Track trong khúc 3–7, đủ gid 1–15, mỗi Track có khối tại cả 5 frame, Outside tại F8. Không còn cuboid Shape riêng lẻ trong khúc này.
- Backup chứa cả các Shape ở ngoài khúc 3–7 từ bản Phase 1 của nhóm. Công cụ ghép lọc theo đúng khúc của STT 2.
- SHA256 bản gốc: `d89525347fce2804f9121f6636a0b92816e7466b6e0f9225e4096fa59614867e`. Không chỉnh sửa bản gốc sau kiểm chéo.

## Bàn giao cho Phách tại frame 7

- Dùng [bảng gid và tọa độ F7](phuc_p2_ban_giao_frame7.csv) để đối chiếu từng vật.
- `SO_ID.csv` đã kéo dài frame cuối của gid 1–15 đến F7; giữ nguyên người cấp và frame đầu của Hòa.
- Tham chiếu bản Phách: nhánh `phach-phase2-review`, commit `ed910c63cf2e515d2b00d285df39806c785dad69`, file `nop_bai/p2/3.json`. Nhánh này chưa nằm trong main tại thời điểm kiểm tra.
- Tham chiếu bản Hòa: main commit `10316dcfe7fe6013c3a9dec963800c65dc60c95d`, file `nop_bai/p2/1.json`.

## Kiểm tra tự động ở hai đầu nối

- F3: Hòa ↔ Phúc: 0 dòng bất đồng. {}
- F7: Phúc ↔ Phách: 3 dòng bất đồng. {'kích thước lệch quá 15%': 3}

Chi tiết: [các dòng cần kiểm tra](phuc_p2_khac_biet_frame3_frame7.csv). Ngưỡng dùng đúng `tools/ghep.py`: ghép cặp theo khoảng cách tâm XY tối đa 2 m; báo lệch kích thước >15%, yaw >15°, khác lớp, khác/thiếu gid và vật chỉ có ở một bản. Không tự sửa nhãn của người khác.

| gid | Lớp | Tâm F7 (x, y), m | L × W × H tại F7, m |
|---:|---|---|---|
| 1 | Car | (15.607, 6.094) | 3.546 × 1.900 × 1.420 |
| 2 | Pedestrian | (14.455, -5.049) | 0.733 × 0.703 × 1.912 |
| 3 | Pedestrian | (14.076, -6.032) | 0.750 × 0.660 × 1.912 |
| 4 | Pedestrian | (14.113, -6.773) | 0.649 × 0.579 × 1.912 |
| 5 | Pedestrian | (14.192, -7.511) | 0.750 × 0.720 × 1.912 |
| 6 | Pedestrian | (13.694, -8.330) | 0.630 × 0.698 × 1.805 |
| 7 | Pedestrian | (21.418, -9.254) | 0.549 × 0.639 × 1.912 |
| 8 | Pedestrian | (33.650, -3.814) | 0.750 × 0.607 × 1.720 |
| 9 | Pedestrian | (33.986, -4.554) | 0.750 × 0.607 × 1.720 |
| 10 | Pedestrian | (33.783, -5.203) | 0.750 × 0.607 × 1.720 |
| 11 | Cyclist | (22.403, 4.153) | 1.470 × 0.694 × 1.662 |
| 12 | Car | (23.936, 6.109) | 4.181 × 1.900 × 1.579 |
| 13 | Pedestrian | (22.726, 7.991) | 0.458 × 0.530 × 1.720 |
| 14 | Pedestrian | (22.666, 8.663) | 0.361 × 0.576 × 1.880 |
| 15 | Van | (34.814, 3.529) | 4.100 × 1.953 × 1.995 |

## Ba ca kích thước đã chốt theo bản Phúc

| gid | Kích thước Phúc L × W × H (m) | Kích thước Phách L × W × H (m) | Trục vượt 15% |
|---:|---|---|---|
| 2 | 0.733 × 0.703 × 1.912 | 1.009 × 0.703 × 1.912 | L: 37.6% |
| 11 | 1.470 × 0.694 × 1.662 | 2.114 × 0.694 × 1.662 | L: 43.8% |
| 13 | 0.458 × 0.530 × 1.720 | 0.620 × 0.636 × 1.720 | L: 35.4%, W: 20.1% |

**Kết luận do Phúc xác nhận:** Phách đã đồng ý dùng kích thước của Phúc tại F7. Phách lấy `nop_bai/p2/2.json` và bảng bàn giao F7 trong báo cáo này để đối chiếu đúng vật/gid, tiếp tục nối Track trong phần mình và chỉnh kích thước theo phương án đã chốt, đặc biệt gid 2, 11 và 13. Phách tự sửa trên CVAT, xuất lại `nop_bai/p2/3.json`, giữ nguyên bản gốc của mình.

Các số liệu bất đồng ở trên là kết quả trước khi Phách áp dụng phương án này. Chưa kiểm tra bản Phách sau sửa nên chưa đánh dấu đã hết lỗi trong dữ liệu xuất. Không có bất đồng gid tại F7 trong lần kiểm tra trước sửa.

Kết quả kiểm tra sau bàn giao

Phách đã push bản sau sửa lên main tại commit 94fab19. Đối chiếu lại bản làm việc của Hòa, Phúc và Phách cho kết quả 0 dòng bất đồng tại frame 3 giữa Hòa và Phúc, 0 dòng bất đồng tại frame 7 giữa Phúc và Phách. Ba ca kích thước nêu ở phần trước đã được xử lý trong bản Phách; các bảng và số liệu cũ được giữ để thể hiện quá trình kiểm chéo. Bản gốc của Phúc không thay đổi.
