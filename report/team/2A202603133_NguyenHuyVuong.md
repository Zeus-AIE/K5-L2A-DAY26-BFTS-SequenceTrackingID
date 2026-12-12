# Báo cáo cá nhân — Nguyễn Huy Vượng (`2A202603133`)

## 1. Thông tin thành viên

- Họ tên: Nguyễn Huy Vượng
- MSSV: `2A202603133`
- Email: Chờ bổ sung
- STT trong nhóm BFTS (khớp `<số>.json`): 5
- Khúc phụ trách (frame): `16–24` (gối frame `16` với STT 4 — Trịnh Đức Mạnh)
- Vai trò trong nhóm: Tổng hợp báo cáo nhóm ([group_report.md](group_report.md)) và số liệu bất đồng trước/sau; kiểm chéo vòng tròn khúc `0–3` của STT 1 (Lã Thái Hòa)

## 2. Phần việc phụ trách

Tôi phụ trách gán cuboid 3D (Phase 1) và nối Track / gán `gid` (Phase 2) trên CVAT 2.81.0 cho khúc **frame `16–24`**, thực hiện kiểm chéo vòng tròn khúc `0–3` của STT 1, đối chiếu frame gối `16` với STT 4, cập nhật [SO_ID.csv](../../SO_ID.csv) cho phần cuối chuỗi (`16–24`) và tổng hợp báo cáo nhóm [report/team/group_report.md](group_report.md).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia đọc [GUIDELINE.md](../../GUIDELINE.md) và áp dụng thống nhất các quyết định nhóm ghi trong [QUYET_DINH.md](../../QUYET_DINH.md) (đặc biệt loại bỏ vật đã ra khỏi ảnh camera RGB và không gán xe buýt thành `Truck`).
- **Phase 1 (cuboid — khúc `16–24`):**
  - Tự gán tay trên CVAT 2.81.0 (task `P1`, chế độ `Shape`, để trống `gid`) cho đủ 9 frame `16–24` và lưu bản gốc trước kiểm chéo tại [`nop_bai/p1/goc/5.json`](../../nop_bai/p1/goc/5.json) gồm **127 cuboid** (`F16..18`: 15 khối/frame, `F19..20`: 14, `F21`: 13, `F22`: 14, `F23`: 13, `F24`: 14).
  - Sau khi nhận phản hồi kiểm chéo từ STT 4 (Trịnh Đức Mạnh) và đối chiếu frame gối `16` bằng `tools/ghep.py`, tôi đã chỉnh trực tiếp trên CVAT và xuất lại bản làm việc [`nop_bai/p1/5.json`](../../nop_bai/p1/5.json) (giữ nguyên `goc/5.json`): bỏ 8 vật ngoài ảnh RGB tại F16, bổ sung `Car (31.4, 6.6)`, xoay lại hướng 3 `Pedestrian` xa bên phải và đồng bộ kích thước các khối `Pedestrian` / `Car` tại F16. Kết quả chạy `tools/ghep.py` đủ 5 thành viên đạt **0 bất đồng (312 cuboid)**.
- **Kiểm chéo & sửa lỗi:**
  - Thực hiện kiểm chéo vòng tròn `STT 5 → STT 1` (khúc `0–3`) và ghi nhận 4 mục cụ thể vào [KIEM_CHEO.md](../../KIEM_CHEO.md) (thiếu xe ở F0–F1, `Car (24.1, 6.2)` ngược hướng 180° ở F3, rà lớp `Car`/`Van` tại `(39.0, 3.4)` và thuộc tính `uncertain = có` bị bật hàng loạt).
  - Phối hợp với STT 4 xử lý trọn vẹn 16 dòng bất đồng ban đầu tại frame gối `16` về **0 dòng** và cập nhật trạng thái vào [KIEM_CHEO.md](../../KIEM_CHEO.md).
- **Phase 2 (tracking & `gid` — khúc `16–24`):**
  - Mở `nhom_p1.zip` tạo task `P2` trên CVAT, nối các cuboid cùng vật trên khúc `16–24` thành Track và gán đúng `gid` nhận bàn giao từ STT 4 tại frame gối `16`: `8, 9, 10` (3 `Pedestrian` bên phải đi tới F24), `12` (`Car` gần bên trái tới F24), `13, 14` (2 `Pedestrian` bên trái tới F18), `15` (`Van` tới F24), `16` (`Car` xa bên trái tới F24), và cấp mới **`gid = 17`** cho `Car` mới xuất hiện ở F24 `(38.9, 6.6)`.
  - Lưu bản gốc [`nop_bai/p2/goc/5.json`](../../nop_bai/p2/goc/5.json) và bản làm việc [`nop_bai/p2/5.json`](../../nop_bai/p2/5.json), cập nhật [SO_ID.csv](../../SO_ID.csv) cho toàn bộ `gid 1–17` đến hết frame `24`. Chạy `tools/ghep.py ... --track` đủ 5 thành viên cho kết quả **17 Track, 0 khối lẻ, 0 dòng bất đồng**.

## 4. Bằng chứng

- Bản gốc cá nhân: [`nop_bai/p1/goc/5.json`](../../nop_bai/p1/goc/5.json), [`nop_bai/p2/goc/5.json`](../../nop_bai/p2/goc/5.json)
- Bản sau sửa: [`nop_bai/p1/5.json`](../../nop_bai/p1/5.json), [`nop_bai/p2/5.json`](../../nop_bai/p2/5.json)
- Ghi nhận khác: [`KIEM_CHEO.md`](../../KIEM_CHEO.md), [`SO_ID.csv`](../../SO_ID.csv), [`report/team/group_report.md`](group_report.md)

## 5. Tự đánh giá và bài học rút ra

- Dùng **Propagate (`Ctrl+B`)** giúp giữ kích thước vật ổn định giữa các frame, nhưng bắt buộc phải đối chiếu ảnh camera RGB ở từng frame để xóa kịp thời các vật đã đi ra ngoài khung ảnh và kiểm tra lại hướng mũi khối (tránh để nguyên góc `yaw = 0°`).
- Tại frame gối `16`, việc đối chiếu cụ thể bằng tọa độ `(x, y)` và khoảng cách hiển thị trên CVAT giúp hai thành viên chốt nhanh cả lớp, kích thước lẫn `gid` mà không bị tráo ID giữa các vật đứng sát nhau.
