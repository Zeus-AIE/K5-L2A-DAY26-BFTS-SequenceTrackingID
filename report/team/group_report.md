# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: **BFTS** (`L2A`)
- Số thành viên: **5** (STT 1–5 khớp `1.json`..`5.json` theo khúc `0–3`, `3–7`, `7–11`, `11–16`, `16–24`)
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

- Nhóm phân chia rõ vai trò ngay đầu buổi: STT 1 (Lã Thái Hòa) làm trưởng nhóm và ghép hai phase; STT 2 (Phan Lê Hoàng Phúc) giữ [QUYET_DINH.md](../../QUYET_DINH.md); STT 3 (Nguyễn Thế Phách) giữ [SO_ID.csv](../../SO_ID.csv); STT 4 (Trịnh Đức Mạnh) làm QC và giữ [KIEM_CHEO.md](../../KIEM_CHEO.md); STT 5 (Nguyễn Huy Vượng) tổng hợp báo cáo nhóm.
- Trong quá trình gán độc lập và kiểm chéo vòng tròn Phase 1, nhóm phát hiện các khác biệt chính về phạm vi ảnh RGB, cách phân loại xe buýt, phân biệt `Car`/`Van`, hướng người đi bộ và tiêu chuẩn kích thước; toàn bộ được tổng hợp thành các mục chốt trong [QUYET_DINH.md](../../QUYET_DINH.md) (mục #1–#14) và lịch sử xử lý trong [KIEM_CHEO.md](../../KIEM_CHEO.md).
- Các quy ước quan trọng đã thống nhất:
  1. **Chỉ gán vật nhìn thấy trong ảnh camera RGB** (bỏ các `Pedestrian` có `x < 0` nằm sau xe và các vật đã trôi ra ngoài khung ảnh từ F14–F16).
  2. **Không gán xe buýt thành `Truck`** vì Bus nằm ngoài bộ 5 lớp của guideline.
  3. **Thống nhất xe làn ngược chiều bên trái là `Van`** và chuẩn hóa kích thước/hướng tại cả 4 frame gối (`3`, `7`, `11`, `16`) trước khi chốt mốc `Phase 1` (commit `c3196ac`).
  4. **Phase 2 bàn giao `gid` tuần tự từ STT 1 → STT 5** kèm tọa độ `(x, y)` tại frame gối trong [SO_ID.csv](../../SO_ID.csv) (tổng cộng 17 `gid` cho cả chuỗi `0–24`).

## 3. Số liệu bất đồng trước và sau xử lý

Số liệu trích trực tiếp từ các lần chạy `tools/ghep.py` trên đủ 5 bản làm việc của nhóm (lần đầu khi đủ 5 người và bản chốt cuối cùng):

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 32 *(tại lần ghép đủ 5 người sau khi chốt F3/F7 còn 31 dòng ở F11 & F16)* | **0** | Vật chỉ có ở một bản do khác tiêu chuẩn mép ảnh RGB (`chỉ người k gán`), lệch kích thước > 15% ở `Pedestrian`, và lệch hướng > 15° |
| Phase 2 (`khac_biet_p2.csv`) | 4 *(3 cặp lệch kích thước tại F7 giữa STT 2–3 và 1 ô thiếu `gid = 16` tại F16 giữa STT 4–5)* | **0** | Lệch kích thước Track ở frame gối và bỏ sót `gid` ở khối đơn lẻ |

## 4. Ba ca khó nhất

1. **Vật thấy rõ trong point cloud nhưng đã ra ngoài khung ảnh camera RGB (F3–F7 và F14–F16):**
   - *Ý kiến khác nhau:* Ban đầu một số thành viên gán dựa vào point cloud cố định (như 4 `Pedestrian` có `x < 0` ở F3–F7 của STT 2 và 8 vật gần xe ở F16 của STT 5), trong khi thành viên kề bên bỏ đi vì không thấy trên ảnh RGB.
   - *Cách chốt & lý do:* Theo [GUIDELINE.md](../../GUIDELINE.md) ("Gán vật nhìn thấy trong ảnh camera"), nhóm chốt trong [QUYET_DINH.md](../../QUYET_DINH.md) (#13) bỏ toàn bộ các khối nằm ngoài ảnh RGB ở bản làm việc (giữ nguyên `goc/`).
2. **Xe buýt giữa đường ở đầu chuỗi và xe `Van` ngược chiều làn trái (F0–F11, `gid = 15`):**
   - *Ý kiến khác nhau:* Xe buýt giữa đường ban đầu bị STT 1, STT 3 và STT 4 gán là `Truck`; chiếc xe chạy ngược chiều ở làn trái (`x ≈ 35–39 m, y ≈ 3,5 m`) bị gán lẫn giữa `Car` và `Van` với chiều dài lệch > 15%.
   - *Cách chốt & lý do:* Đối chiếu ảnh camera, nhóm chốt xe buýt nằm ngoài 5 lớp nên không gán (#10, #14), còn xe làn ngược chiều là `Van` (#12) và đồng bộ kích thước tại các frame gối `3`, `7`, `11`.
3. **Xe `Car` đỗ thứ 3 bên lề trái (`gid = 16`, F11–F24) và xe `Car` `gid = 12` bị che gián đoạn ở cuối chuỗi (F16–F24):**
   - *Ý kiến khác nhau:* Ở F16–F24, hai xe đỗ lề trái bị che khuất giữa chừng rồi xuất hiện lại ở F22/F24, dẫn đến dễ bị bỏ sót hoặc tách thành khối lẻ / mất `gid` khi gộp Track trên CVAT.
   - *Cách chốt & lý do:* Nhóm thống nhất giữ đúng `gid = 12` và `gid = 16` xuyên suốt từ F11/F16 đến F24 (cấp thêm `gid = 17` cho xe `Car` mới xuất hiện ở F24) để `tools/ghep.py --track` nối trọn vẹn 17 Track liên tục với 0 lỗi.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp và bằng chứng của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và 5 tệp báo cáo cá nhân:
- STT 1 — Lã Thái Hòa: [`2A202603069_LaThaiHoa.md`](2A202603069_LaThaiHoa.md)
- STT 2 — Phan Lê Hoàng Phúc: [`2A202603180_PhanLeHoangPhuc.md`](2A202603180_PhanLeHoangPhuc.md)
- STT 3 — Nguyễn Thế Phách: [`2A202603045_NguyenThePhach.md`](2A202603045_NguyenThePhach.md)
- STT 4 — Trịnh Đức Mạnh: [`2A202603167_TrinhDucManh.md`](2A202603167_TrinhDucManh.md)
- STT 5 — Nguyễn Huy Vượng: [`2A202603133_NguyenHuyVuong.md`](2A202603133_NguyenHuyVuong.md)

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- **Bổ sung ví dụ minh họa về biên ảnh RGB:** Nhấn mạnh cách đối chiếu hình chiếu khung nhìn camera khi xe di chuyển để tránh gán các vật chỉ còn trong point cloud (đặc biệt `x < 0` hoặc sát góc dưới ảnh).
- **Làm rõ các phương tiện ngoài 5 lớp:** Ghi chú rõ ngay trong bảng lớp của `GUIDELINE.md` rằng xe buýt (`Bus`) không gán thành `Truck`.
- **Chuẩn hóa bảng bàn giao frame gối có tọa độ `(x, y)`:** Khi bàn giao `gid` giữa hai thành viên ở Phase 2, luôn kèm tọa độ `(x, y)` tại frame gối như nhóm đã áp dụng ở `SO_ID.csv` và báo cáo QC để tránh tuyệt đối việc tráo ID giữa các người đi bộ đứng sát nhau.
