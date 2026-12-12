# Team · Day 26

## Thông tin nhóm

- Tên nhóm: BFTS
- Lớp / Level: Lớp A, Level 2 (`L2A`)
- Repo nhóm: [K5-L2A-DAY26-BFTS-SequenceTrackingID](https://github.com/Zeus-AIE/K5-L2A-DAY26-BFTS-SequenceTrackingID)

## Thành viên

Danh sách và thứ tự STT lấy từ Day 25 (P1–P5). Khúc frame theo bảng nhóm 5 người trong [PHOI_HOP.md](PHOI_HOP.md). STT khớp với tên tệp cá nhân `1.json` đến `5.json` ở cả hai phase.

| STT | Họ tên | MSSV | Email | Khúc (frame) | Vai trò |
| --: | ------ | ---- | ----- | ------------ | ------- |
| 1 | Lã Thái Hòa | 2A202603069 | lathaihoa2003@gmail.com | 0–3 | Trưởng nhóm, quản lý fork và ghép hai phase |
| 2 | Phan Lê Hoàng Phúc | 2A202603180 | Chờ xác nhận | 3–7 | Giữ guideline, ghi quyết định hiệu chỉnh vào `QUYET_DINH.md` |
| 3 | Nguyễn Thế Phách | 2A202603045 | Chờ xác nhận | 7–11 | Giữ `SO_ID.csv`, điều phối bàn giao `gid` ở frame gối |
| 4 | Trịnh Đức Mạnh | 2A202603167 | Chờ xác nhận | 11–16 | QC, giữ `KIEM_CHEO.md` và rà hướng, kích thước tại frame gối |
| 5 | Nguyễn Huy Vượng | 2A202603133 | Chờ xác nhận | 16–24 | Tổng hợp báo cáo nhóm và số liệu bất đồng trước/sau |

## Cá nhân

Mỗi thành viên ghi phần việc và bằng chứng của mình trong báo cáo cá nhân dưới `report/team/`, đặt tên tệp theo mẫu MSSV_HoTen.md. Cập nhật đóng góp thực tế trong mục này khi hoàn thành lab.

Lã Thái Hòa phụ trách frame 0 đến frame 3 và vai trò trưởng nhóm. Hòa hoàn tất 58 cuboid trong bản Phase 1 sau kiểm chéo (`nop_bai/p1/1.json`, giữ nguyên `goc/1.json` 62 cuboid) và ghép chốt `nop_bai/p1/nhom.json` (312 cuboid). Trong Phase 2, Hòa nối 15 Track với `gid` từ 1 đến 15 trong `nop_bai/p2/1.json` (giữ nguyên `goc/1.json`), đối chiếu frame gối 3 với Phúc đạt 0 bất đồng và kiểm tra bản ghép toàn nhóm `nop_bai/p2/nhom.json` (17 Track, 0 lỗi). Báo cáo cá nhân được lưu tại `report/team/2A202603069_LaThaiHoa.md`.

Phan Lê Hoàng Phúc phụ trách frame 3 đến frame 7. Phúc hoàn tất 75 cuboid trong bản Phase 1 sau kiểm chéo, nối 15 Track và sử dụng gid từ 1 đến 15 trong Phase 2, đối chiếu đầu nối frame 3 với Hòa và bàn giao frame 7 cho Phách. Phách đã đồng ý lấy kích thước từ bản Phase 2 của Phúc tại frame 7 để điều chỉnh phần của mình. Phúc tổng hợp các kết luận vào sổ quyết định và lưu báo cáo cá nhân tại report/team/2A202603180_PhanLeHoangPhuc.md.

Nguyễn Thế Phách phụ trách frame 7 đến frame 11 và quản lý sổ `SO_ID.csv`. Phách hoàn tất 49 cuboid trong bản Phase 1 sau kiểm chéo (`nop_bai/p1/3.json`, giữ nguyên `goc/3.json` 42 cuboid), đồng bộ frame gối 7 với Phúc và frame gối 11 với Mạnh. Trong Phase 2, Phách nộp `nop_bai/p2/3.json` (giữ nguyên `goc/3.json`) gồm 15 Track và 1 khối `Car` tại frame 11 được cấp `gid 16`, đối chiếu đạt 0 bất đồng tại cả frame 7 và frame 11. Báo cáo cá nhân được lưu tại `report/team/2A202603045_NguyenThePhach.md`.

Trịnh Đức Mạnh phụ trách frame 11 đến frame 16 và vai trò QC của nhóm (`KIEM_CHEO.md`). Mạnh hoàn tất 60 cuboid trong bản Phase 1 sau kiểm chéo (`nop_bai/p1/4.json`, giữ nguyên `goc/4.json` 73 cuboid), thực hiện QC sơ bộ lô STT 1, đối chiếu frame gối 11 với Phách và kiểm chéo vòng tròn khúc 16–24 của Vượng. Trong Phase 2, Mạnh nộp `nop_bai/p2/4.json` (giữ nguyên `goc/4.json`) gồm 11 Track và 1 khối đơn frame tại frame 11 (12 `gid`), đối chiếu frame 11 đạt 0 bất đồng và bàn giao 8 Track tại frame 16 cho Vượng. Báo cáo cá nhân được lưu tại `report/team/2A202603167_TrinhDucManh.md`.

Nguyễn Huy Vượng phụ trách frame 16 đến frame 24 và tổng hợp báo cáo nhóm (`report/team/group_report.md`). Vượng hoàn tất bản Phase 1 sau kiểm chéo (`nop_bai/p1/5.json`, giữ nguyên `goc/5.json` 127 cuboid) và kiểm chéo vòng tròn khúc 0–3 của Hòa. Trong Phase 2, Vượng tiếp nhận 8 `gid` tại frame 16, cấp mới `gid 17` cho `Car` ở frame 24, nộp `nop_bai/p2/5.json` và `nop_bai/p2/goc/5.json`, cập nhật `SO_ID.csv` đến frame 24 và ghép chốt `nop_bai/p2/nhom.json` (17 Track, 0 lỗi). Báo cáo cá nhân được lưu tại `report/team/2A202603133_NguyenHuyVuong.md`.
