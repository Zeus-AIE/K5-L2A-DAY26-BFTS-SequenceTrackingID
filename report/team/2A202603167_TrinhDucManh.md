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
- **Phase 1 (cuboid — khúc 11–16, đã chốt trên `main` tại `c3196ac`):**
  - Tự gán tay trên CVAT 2.81.0 (task `P1`, chế độ `Shape`, để trống `gid`) và lưu nguyên bản gốc tại [`nop_bai/p1/goc/4.json`](../../nop_bai/p1/goc/4.json) gồm **73 cuboid** (F11=13, F12..F16=12; `73/73` khối đều có ≥ 36 điểm LiDAR và bám sát mặt đường).
  - Sau khi đồng bộ các quyết định #10, #13, #14 và đối chiếu từng ảnh `rgb.jpg` F11–F16, tôi chỉnh sửa trực tiếp trên CVAT và xuất lại bản làm việc [`nop_bai/p1/4.json`](../../nop_bai/p1/4.json) gồm **60 cuboid** (F11=12, F12=11, F13=11, F14=9, F15=9, F16=8; gồm 36 `Pedestrian`, 15 `Car`, 6 `Van`, 3 `Cyclist`; gắn đúng `truncated = có` cho 6 khối chạm mép ảnh; giữ nguyên bản gốc `goc/4.json`).
  - Kết quả chốt Phase 1 toàn nhóm trên `main`: `tools/kiem_tra.py --phase 1 --so-nguoi 5` đạt **0 lỗi, 0 cảnh báo**; `tools/ghep.py` ghép được **312 khối**, **0 dòng bất đồng** trong `khac_biet_p1.csv`.
- **Kiểm chéo & QC (đã thực hiện có bằng chứng):**
  - **QC sơ bộ lô STT 1 (`1.json`, frame 0–3, 62 cuboid):** phát hiện 9 lỗi (trong đó lỗi đảo hướng 180° tại F3, thiếu `goc/1.json`, và lớp `Van` đã được STT 1 cập nhật trên `main`).
  - **Ghép thử đủ 5 thành viên Phase 1 (`tools/ghep.py`):** phát hiện 32 dòng bất đồng ban đầu trong `khac_biet_p1.csv` (1 dòng F3 `1-2`, 15 dòng F11 `3-4`, 16 dòng F16 `4-5`).
  - **Đối chiếu frame gối 11 Phase 1 (`STT 4 ↔ STT 3`):** ghi nhận chi tiết trong [KIEM_CHEO.md](../../KIEM_CHEO.md); sau khi STT 3 đồng bộ lại F11, đối chiếu đạt **0 bất đồng**.
  - **Kiểm chéo vòng tròn Phase 1 (`STT 4 → STT 5`, frame 16–24, 127 cuboid):** ghi nhận vào [KIEM_CHEO.md](../../KIEM_CHEO.md) 4 nhóm lỗi chính của `5.json` (8 vật ngoài ảnh RGB tại F16, sót `Car (31.4, 6.6)` ở F16, 27 khối `Pedestrian` xa bên phải ngược hướng 180° xuyên suốt F16–F24, và 6 khối `Pedestrian` bên trái F16–F18 bị cụt chiều cao); sau khi STT 5 sửa trên CVAT và xuất lại, đối chiếu F16 đạt **0 bất đồng**.
- **Phase 2 (tracking & `gid` — khúc 11–16):**
  - Tạo task `P2` trên CVAT local từ bản ghép `nhom_p1.zip`, gộp thủ công các cuboid cùng vật ở khúc **frame 11–16** thành **11 Track** (`gid`: `1, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16`) với keyframe `outside = true` ngay sau frame cuối của từng vật (`F14` cho `gid 1, 11`; `F16` cho `gid 7`; `F17` cho 8 Track còn lại), và giữ **1 khối đơn frame** tại F11 cho `Pedestrian (15.79, -5.13)` có `gid = 2` (vật kết thúc đúng ở F11). Tổng cộng 60 cuboid trên 12 `gid`, không phát sinh vật mới trong F12–F16.
  - Xuất nguyên văn Backup Task `annotations.json` lưu vào cả bản gốc [`nop_bai/p2/goc/4.json`](../../nop_bai/p2/goc/4.json) (SHA256: `e3c4de41f485f6983b7f47fe11849d68be2053f765ff34d0cd13978d8ebd1030`, không chỉnh sửa sau này) và bản làm việc [`nop_bai/p2/4.json`](../../nop_bai/p2/4.json).
  - **Kiểm tra đầu nối frame gối 11 (`STT 3 ↔ STT 4`) bằng `tools/ghep.py --track`:** khớp đủ **12/12 vật**, **0 dòng bất đồng** (`d_xy = 0,000 m`, lệch góc `0,00°`, lệch kích thước `0,0%`, khớp 12/12 `gid` với `nop_bai/p2/3.json` của Phách). Ghép liên tiếp 4 bản `1..4` (F0–F16) thu được **16 Track, 0 lỗi**.
  - **Cập nhật [SO_ID.csv](../../SO_ID.csv) & bàn giao frame 16 cho STT 5 (Nguyễn Huy Vượng):** kéo dài `frame_cuoi` đến `13` (`gid 1, 11`), `15` (`gid 7`), `16` (`gid 8, 9, 10, 12, 13, 14, 15, 16`), giữ nguyên `frame_dau` và `nguoi_cap`. Danh sách **8 Track bàn giao tại frame 16** cho STT 5 nối tiếp F16–F24 (vật mới từ F17 trở đi cấp từ `gid 17`):

| `gid` | Lớp        | Tâm F16 `(x, y, z)` (m) | Kích thước `L × W × H` (m) | Góc `yaw` (°) |
| ----: | ---------- | ----------------------- | -------------------------- | ------------- |
|     8 | Pedestrian | `(30.35, -3.30, 0.44)`  | `0.80 × 0.69 × 1.92`       | `-173.5°`     |
|     9 | Pedestrian | `(30.68, -4.03, 0.45)`  | `0.69 × 0.58 × 1.92`       | `-178.0°`     |
|    10 | Pedestrian | `(30.62, -4.79, 0.44)`  | `0.86 × 0.64 × 1.90`       | `175.1°`      |
|    12 | Car        | `(23.33, 6.48, 0.32)`   | `3.89 × 1.85 × 1.68`       | `-175.1°`     |
|    13 | Pedestrian | `(24.59, 8.47, 0.44)`   | `0.55 × 0.56 × 1.92`       | `8.9°`        |
|    14 | Pedestrian | `(24.63, 9.06, 0.40)`   | `0.59 × 0.55 × 1.87`       | `8.9°`        |
|    15 | Van        | `(26.25, 3.97, 0.58)`   | `4.71 × 2.18 × 2.14`       | `-175.7°`     |
|    16 | Car        | `(31.44, 6.61, 0.22)`   | `3.89 × 1.90 × 1.44`       | `-175.3°`     |

## 4. Bằng chứng

- Bản gốc cá nhân Phase 1 (73 cuboid, giữ nguyên trước kiểm chéo): [`nop_bai/p1/goc/4.json`](../../nop_bai/p1/goc/4.json)
- Bản sau sửa Phase 1 (60 cuboid): [`nop_bai/p1/4.json`](../../nop_bai/p1/4.json)
- Bản gốc cá nhân Phase 2 (11 Track + 1 Shape đơn frame F11, 12 `gid`, giữ nguyên trước kiểm chéo): [`nop_bai/p2/goc/4.json`](../../nop_bai/p2/goc/4.json)
- Bản làm việc Phase 2: [`nop_bai/p2/4.json`](../../nop_bai/p2/4.json)
- Sổ mã tracking cập nhật `frame_cuoi` đến F16: [`SO_ID.csv`](../../SO_ID.csv)
- Biên bản kiểm chéo & QC do STT 4 cập nhật (Phase 1 & Phase 2): [`KIEM_CHEO.md`](../../KIEM_CHEO.md)
- Sổ quyết định có tổng hợp mục QC #1–#9 từ STT 4: [`QUYET_DINH.md`](../../QUYET_DINH.md)

## 5. Tự đánh giá và bài học rút ra

- Đối chiếu trực tiếp từng ảnh `rgb.jpg` theo từng frame là bước cực kỳ quan trọng vì point cloud bài lab dùng hệ tọa độ cố định trong khi camera tiến dần về phía trước; nếu chỉ nhìn point cloud rất dễ giữ nhầm các vật đã đi ra sau góc nhìn camera (như xe xanh và người đi xe đạp từ F14 trở đi).
- Sao lưu ngay `nop_bai/p1/goc/4.json` ngay sau khi hoàn tất gán tay lần đầu giúp an tâm sửa bản làm việc `nop_bai/p1/4.json` theo các quyết định mới nhất của nhóm (#10, #13, #14) mà không ảnh hưởng tính nguyên vẹn của bản gốc chấm điểm cá nhân.
