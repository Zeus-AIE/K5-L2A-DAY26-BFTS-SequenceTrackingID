# Báo cáo cá nhân — Trịnh Đức Mạnh

## 1. Thông tin thành viên

- Họ tên: Trịnh Đức Mạnh
- MSSV: `2A202603167`
- Email: Chờ bổ sung
- STT trong nhóm BFTS: 4
- Khúc phụ trách (frame): 11–16 (gối frame 11 với STT 3 và frame 16 với STT 5; gồm cả frame hiệu chỉnh 12)
- Vai trò trong nhóm: QC, giữ `KIEM_CHEO.md` và rà hướng, kích thước tại các frame gối (`3`, `7`, `11`, `16`)

## 2. Phần việc phụ trách

Tôi phụ trách hai mảng công việc song song trong nhóm BFTS:
1. **Gán nhãn thủ công trên CVAT 2.81.0** cho khúc **frame 11–16** ở cả Phase 1 (cuboid chế độ `Shape`, lưu bản gốc `nop_bai/p1/goc/4.json` và bản sau sửa `nop_bai/p1/4.json`) và Phase 2 (gộp `Track`, nhận `gid` tại frame 11 từ STT 3, cấp `gid` mới cho vật phát sinh ở frame 12–16, bàn giao tại frame 16 cho STT 5, lưu `nop_bai/p2/goc/4.json` và `nop_bai/p2/4.json`).
2. **Đảm nhiệm vai trò QC của nhóm**: quản lý [KIEM_CHEO.md](../../KIEM_CHEO.md), thực hiện kiểm chéo vòng tròn cho khúc của STT 5 (frame 16–24), đồng thời rà soát tính hợp lệ dữ liệu, sai lệch hướng (> 15°), kích thước (> 15%) và các bất đồng tại frame gối trong `khac_biet_p1.csv` và `khac_biet_p2.csv`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Chờ cả nhóm họp chốt bảng thống nhất tại [QUYET_DINH.md](../../QUYET_DINH.md) (STT 2 phụ trách ghi sổ); đã rà trước ca cần thống nhất tại frame 2–3 (phân lớp `Car` hay `Van` cho xe ngược chiều làn trái tại `(39.05, 3.36)` / `(38.22, 3.42)`).
- **Phase 1 (cuboid — khúc 11–16):** Đang chờ bản gán thủ công trực tiếp trên CVAT 2.81.0 cho frame 11–16 (tuân thủ [RULES.md](../../RULES.md), không dùng mô hình dự đoán hay nhãn có sẵn để tự sinh cuboid). Sau khi gán tay xong sẽ xuất nguyên bản vào `nop_bai/p1/goc/4.json` và `nop_bai/p1/4.json`.
- **Kiểm chéo & QC sơ bộ (đã thực hiện có bằng chứng):**
  - Đã kiểm định đầy đủ **1/5 lô Phase 1 hiện có trong repo** là [`nop_bai/p1/1.json`](../../nop_bai/p1/1.json) (STT 1 — Lã Thái Hòa, frame `0–3`, tổng **62 cuboid**: F0=15, F1=15, F2=16, F3=16; gồm 44 `Pedestrian`, 10 `Car`, 4 `Cyclist`, 4 `Truck`) đối chiếu trực tiếp với point cloud `.pcd` và ảnh camera `rgb.jpg` trong [`cvat/d26_nhom_backup.zip`](../../cvat/d26_nhom_backup.zip).
  - Xác nhận các hạng mục đạt: `62/62` khối trong ngưỡng `≤ 40 m` (xa nhất `39,19 m`), `62/62` khối có `≥ 10` điểm LiDAR bên trong (thấp nhất `20` điểm), `62/62` khối để trống `gid` và ở chế độ `Shape`, cao độ đáy khớp mặt đường tốt.
  - Ghi nhận **9 hạng mục cần sửa/rà soát** vào [KIEM_CHEO.md](../../KIEM_CHEO.md), nổi bật là: lỗi đảo hướng 180° trên `Car (24.10, 6.18)` ở frame gối 3 (`yaw = 360.0°` thay vì `±180.0°`), thiếu bản gốc `nop_bai/p1/goc/1.json`, 2 `Pedestrian` nhảy góc > 15° từ F2→F3 (`18,5°` và `18,0°`), nghi ngờ sót xe đỗ thứ 3 bên lề trái (`29–30` điểm LiDAR ở F0/F3), lỗi gắn tràn lan `uncertain = có` (`50/62` khối) và `truncated = có` (`17/62` khối nằm trong khung hình).
  - Đã chạy công cụ kiểm tra chính thức `tools/kiem_tra.py --phase 1 --so-nguoi 5` (ghi nhận `10 lỗi, 1 cảnh báo`) và `--phase 2 --so-nguoi 5` (ghi nhận `24 lỗi, 2 cảnh báo`) để lập danh sách bàn giao các mục còn thiếu cho cả nhóm.
  - Kiểm chéo vòng tròn `STT 4 → STT 5` (frame 16–24) và rà `khac_biet_p1.csv`: chờ STT 5 đẩy `nop_bai/p1/5.json` và đủ 5 tệp để ghép.
- **Phase 2 (tracking & `gid`):** Chờ chốt Phase 1, tạo `nhom_p1.zip`, nhận `gid` tại frame 11 từ STT 3 qua [SO_ID.csv](../../SO_ID.csv) và hoàn tất tracking thủ công trên CVAT cho frame 11–16.

## 4. Bằng chứng

- Biên bản kiểm chéo & QC do STT 4 cập nhật: [`KIEM_CHEO.md`](../../KIEM_CHEO.md)
- Lô Phase 1 đã kiểm định (62 cuboid, frame 0–3): [`nop_bai/p1/1.json`](../../nop_bai/p1/1.json)
- Bản gốc cá nhân STT 4 (chờ xuất từ CVAT sau khi gán tay): `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa STT 4 (chờ xuất sau kiểm chéo): `nop_bai/p1/4.json`, `nop_bai/p2/4.json`

## 5. Tự đánh giá và bài học rút ra

- Việc kiểm định sớm lô đầu tiên bằng đối chiếu cả ba nguồn (tọa độ/góc trong JSON, mật độ điểm trong point cloud `.pcd` và ảnh camera `rgb.jpg`) giúp phát hiện sớm các lỗi dễ bị bỏ qua bằng mắt thường như đảo hướng 180° ngay tại frame gối (`360°` so với `-180°`) và lỗi thuộc tính mặc định `uncertain`/`truncated` lặp lại hàng loạt khi sao chép khung trên CVAT.
- Khi tiến hành gán tay khúc `11–16`, cần khóa sẵn thói quen kiểm tra lại thuộc tính `uncertain = không`, `truncated = không` trước khi tạo khối mới, kiểm tra chiều mũi khối nhất quán ở hai frame gối (`11` và `16`), và sao lưu ngay bản gốc vào `goc/4.json` trước bất kỳ chỉnh sửa kiểm chéo nào.
