# Báo cáo cá nhân — Nguyễn Thế Phách (2A202603045)

## 1. Thông tin thành viên

- Họ tên: Nguyễn Thế Phách
- MSSV: 2A202603045
- STT trong nhóm: 3
- Khúc phụ trách: frame 7–11
- Vai trò theo phân công: giữ `SO_ID.csv`, điều phối bàn giao `gid` ở frame gối

## 2. Phần việc phụ trách

Phụ trách gán cuboid 3D trên CVAT cho frame 7–11. Trong Phase 2, quản lý sổ `SO_ID.csv`, nhận `gid` từ Hoàng Phúc ở frame 7 và bàn giao cho Đức Mạnh ở frame 11.

## 3. Đóng góp cụ thể

- **Trước kiểm chéo:** Đã gán và lưu bản gốc gồm 42 cuboid ở frame 7–11, với 14 khối ở frame 7, 10 ở frame 8 và 6 ở mỗi frame từ 9 đến 11.
- **Sau đối chiếu frame 7 với Hoàng Phúc:** Đã cập nhật frame 7 theo kết quả ghi trong biên bản kiểm chéo. Bản nộp có 47 cuboid, gồm 19 ở frame 7, 10 ở frame 8 và 6 ở mỗi frame từ 9 đến 11. Còn chờ đối chiếu frame 11 với Đức Mạnh.

## 4. Bằng chứng

- [Bản gốc Phase 1](../../nop_bai/p1/goc/3.json)
- [Bản nộp Phase 1](../../nop_bai/p1/3.json)
- [Biên bản kiểm chéo frame 7](../../KIEM_CHEO.md)

## 5. Tự đánh giá và bài học rút ra

Đã xuất dữ liệu cho đủ 5 frame được giao và giữ bản gốc để đối chiếu với bản nộp. Dùng số cuboid theo từng frame để kiểm tra phạm vi bản xuất. Khi rà chất lượng, cần mở lại point cloud và ảnh camera để kiểm tra lớp, độ khít và hướng của từng khối.

Lần sau, ưu tiên đối chiếu hai frame gối 7 và 11 với các bạn phụ trách khúc liền kề trước khi chốt bản nộp. Sang Phase 2, dùng kết quả đối chiếu ở hai frame này để nhận và bàn giao `gid` cho đúng vật.
