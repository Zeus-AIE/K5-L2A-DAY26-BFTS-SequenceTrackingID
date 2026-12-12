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

- **Hiệu chỉnh & đồng thuận nhóm:** Đã đóng góp 9 đầu mục QC ban đầu từ lô STT 1 để STT 2 tổng hợp vào [QUYET_DINH.md](../../QUYET_DINH.md) (mục #1–#9), và áp dụng đầy đủ các quyết định chốt mới nhất (#10, #13, #14 về bỏ xe buýt ngoài 5 lớp và bỏ các vật ra ngoài khung ảnh RGB).
- **Phase 1 (cuboid — khúc 11–16):**
  - Tự gán tay trên CVAT 2.81.0 (task `P1`, chế độ `Shape`, để trống `gid`) và lưu nguyên bản gốc tại [`nop_bai/p1/goc/4.json`](../../nop_bai/p1/goc/4.json) gồm **73 cuboid** (F11=13, F12..F16=12; `73/73` khối đều có ≥ 36 điểm LiDAR và bám sát mặt đường).
  - Sau khi đồng bộ các quyết định #10, #13, #14 và đối chiếu từng ảnh `rgb.jpg` F11–F16, tôi chỉnh sửa trực tiếp trên CVAT và xuất lại bản làm việc [`nop_bai/p1/4.json`](../../nop_bai/p1/4.json) gồm **60 cuboid** (F11=12, F12=11, F13=11, F14=9, F15=9, F16=8; gồm 36 `Pedestrian`, 15 `Car`, 6 `Van`, 3 `Cyclist`; gắn đúng `truncated = có` cho 6 khối chạm mép ảnh; giữ nguyên bản gốc `goc/4.json`).
- **Kiểm chéo & QC (đã thực hiện có bằng chứng):**
  - **QC sơ bộ lô STT 1 (`1.json`, frame 0–3, 62 cuboid):** phát hiện 9 lỗi (trong đó lỗi đảo hướng 180° tại F3, thiếu `goc/1.json`, và lớp `Van` đã được STT 1 cập nhật trên `main`).
  - **Ghép thử đủ 5 thành viên (`tools/ghep.py`):** thu được 306 cuboid toàn chuỗi và 32 dòng bất đồng trong `khac_biet_p1.csv` (1 dòng F3 `1-2`, 15 dòng F11 `3-4`, 16 dòng F16 `4-5`).
  - **Đối chiếu frame gối 11 (`STT 4 ↔ STT 3`):** ghi nhận chi tiết trong [KIEM_CHEO.md](../../KIEM_CHEO.md) các mục STT 3 cần cập nhật tại F11 (trùng 2 khối `Car (15.7, 6.0)`, còn `Truck` Bus, `Car` thay vì `Van`, thiếu 8 vật hiện rõ trên ảnh RGB F11, lệch chiều rộng `Cyclist`).
  - **Kiểm chéo vòng tròn (`STT 4 → STT 5`, frame 16–24, 127 cuboid):** ghi nhận vào [KIEM_CHEO.md](../../KIEM_CHEO.md) 4 nhóm lỗi chính của `5.json`: 8 vật ngoài ảnh RGB tại F16, sót `Car (31.4, 6.6)` ở F16, 27 khối `Pedestrian` xa bên phải ngược hướng 180° (`yaw ≈ 0°`) xuyên suốt F16–F24, và 6 khối `Pedestrian` bên trái F16–F18 bị cụt chiều cao (`1,08 m` / `1,42 m`).
- **Phase 2 (tracking & `gid`):** Chờ đồng bộ xong bất đồng frame gối 11 & 16, chốt `nop_bai/p1/nhom.json`, tạo `nhom_p1.zip`, nhận `gid` tại frame 11 từ STT 3 qua [SO_ID.csv](../../SO_ID.csv) và thực hiện tracking thủ công trên CVAT cho khúc 11–16.

## 4. Bằng chứng

- Bản gốc cá nhân Phase 1 (73 cuboid, giữ nguyên trước kiểm chéo): [`nop_bai/p1/goc/4.json`](../../nop_bai/p1/goc/4.json)
- Bản sau sửa Phase 1 (60 cuboid): [`nop_bai/p1/4.json`](../../nop_bai/p1/4.json)
- Biên bản kiểm chéo & QC do STT 4 cập nhật: [`KIEM_CHEO.md`](../../KIEM_CHEO.md)
- Sổ quyết định có tổng hợp mục QC #1–#9 từ STT 4: [`QUYET_DINH.md`](../../QUYET_DINH.md)
- Bản gốc và bản sau sửa Phase 2 (chờ chốt Phase 1): `nop_bai/p2/goc/4.json`, `nop_bai/p2/4.json`

## 5. Tự đánh giá và bài học rút ra

- Đối chiếu trực tiếp từng ảnh `rgb.jpg` theo từng frame là bước cực kỳ quan trọng vì point cloud bài lab dùng hệ tọa độ cố định trong khi camera tiến dần về phía trước; nếu chỉ nhìn point cloud rất dễ giữ nhầm các vật đã đi ra sau góc nhìn camera (như xe xanh và người đi xe đạp từ F14 trở đi).
- Sao lưu ngay `nop_bai/p1/goc/4.json` ngay sau khi hoàn tất gán tay lần đầu giúp an tâm sửa bản làm việc `nop_bai/p1/4.json` theo các quyết định mới nhất của nhóm (#10, #13, #14) mà không ảnh hưởng tính nguyên vẹn của bản gốc chấm điểm cá nhân.
