# Báo cáo cá nhân — Bùi Lê Đình Văn

## 1. Thông tin thành viên

- Họ tên: Bùi Lê Đình Văn
- MSSV: 2A202603124
- Email: -
- STT trong nhóm (khớp `1.json`): 1
- Khúc phụ trách (frame): 0–4
- Vai trò trong nhóm: Trưởng nhóm: ghép tệp, kiểm và sửa bản ghép, giữ sổ

## 2. Phần việc phụ trách

Phụ trách gán và tracking cuboid trong khúc frame 0–4, ghép các bản thành viên thành bản chung của cả hai phase, cập nhật sổ quyết định và báo cáo kết quả ghép.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia thống nhất vật nằm ngoài ảnh camera, lớp xe thùng và cách xác định kích thước/hướng khối.
- **Phase 1 (cuboid):** Gán cuboid cho khúc 0–4, giữ bản gốc và bản sau kiểm chéo.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo các khúc kề, phối hợp xử lý bất đồng lớp, kích thước và vật thiếu/thừa; ghép bản chung bằng `tools/ghep.py`.
- **Phase 2 (tracking & `gid`):** Gộp toàn bộ chuỗi thành Track, gán `gid` theo `SO_ID.csv` và rà toàn 25 frame bằng chế độ Instance.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Ghi nhận khác: `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Hoàn thành phần cuboid, ghép, tracking và tài liệu theo khúc được phân công. Bài học rút ra là cần thống nhất điều kiện gán và quy tắc kích thước trước khi làm độc lập, đồng thời kiểm tra frame gối sớm để giảm sai lệch ở bản ghép.
