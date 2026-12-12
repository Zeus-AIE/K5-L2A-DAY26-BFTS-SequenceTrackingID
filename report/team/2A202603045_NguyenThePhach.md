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

- **Phase 1:** Đã lưu bản gốc gồm 42 cuboid ở frame 7–11. Sau kiểm chéo, bản nộp có 49 cuboid, gồm lần lượt 15, 10, 6, 6 và 12 khối. Đã đồng bộ 15 khối ở frame gối 7 với Hoàng Phúc và 12 khối ở frame gối 11 với Đức Mạnh.
- **Phase 2:** Đã lưu bản gốc và bản nộp cho frame 7–11. Bản nộp có 15 Track và một khối `Car` xuất hiện riêng ở frame 11. Kiểm tra bằng `tools/ghep.py` cho kết quả không có bất đồng với bản của Hoàng Phúc tại frame 7, nơi hai bản dùng cùng 15 `gid` từ 1 đến 15.
- **Sổ ID và bàn giao:** Đã cập nhật `frame_cuoi` theo lần xuất hiện cuối của từng vật trong khúc phụ trách và ghi `gid 16` cho `Car` tại frame 11 để Đức Mạnh tiếp nhận. Còn chờ bản Phase 2 của Đức Mạnh để đối chiếu `gid` tại frame gối 11.

## 4. Bằng chứng

- [Bản gốc Phase 1](../../nop_bai/p1/goc/3.json)
- [Bản nộp Phase 1](../../nop_bai/p1/3.json)
- [Biên bản kiểm chéo](../../KIEM_CHEO.md)
- [Bản gốc Phase 2](../../nop_bai/p2/goc/3.json)
- [Bản nộp Phase 2](../../nop_bai/p2/3.json)
- [Sổ ID và thông tin bàn giao](../../SO_ID.csv)

## 5. Tự đánh giá và bài học rút ra

Đã giữ bản gốc của cả hai phase để đối chiếu sau khi sửa. Khi rà cuboid ở frame gối, cần so từng vật về lớp, kích thước và hướng bên cạnh số lượng khối. Khi bàn giao Track, cần kiểm tra `gid` của từng vật và cập nhật `frame_cuoi` theo lần xuất hiện cuối thực tế.

Lần sau, ưu tiên đối chiếu sớm hai frame gối với các bạn phụ trách khúc liền kề và chạy lại công cụ kiểm tra sau khi xuất bản sửa.
