# Báo cáo cá nhân — Nguyễn Hán Trường Giang-2A202603112

## 1. Thông tin thành viên

- Họ tên: Nguyễn Hán Trường Giang
- MSSV: 2A202603112
- Email: -
- STT trong nhóm (khớp `3.json`): 3
- Khúc phụ trách (frame): 9–15
- Vai trò trong nhóm: Giữ sổ ID

## 2. Phần việc phụ trách

Phụ trách gán cuboid trong khúc frame 9–15 và hỗ trợ kiểm tra tính nhất quán của `gid` tại các Track đi qua khúc này.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia thống nhất tiêu chuẩn gán và cách phân biệt vật bị che hoặc ngoài vùng camera.
- **Phase 1 (cuboid):** Gán cuboid cho khúc 9–15, giữ bản gốc và bản sau kiểm chéo.
- **Kiểm chéo & sửa lỗi:** Kiểm tra vật thiếu/thừa và kích thước Pedestrian ở các frame gối 9–15; hỗ trợ xử lý xe thùng sai lớp.
- **Phase 2 (tracking & `gid`):** Hỗ trợ ghi nhận `gid`, đối chiếu Track trong khúc 9–15 với `SO_ID.csv` và kiểm tra frame nội suy.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Hoàn thành khúc gán và hỗ trợ kiểm tra sổ ID. Bài học rút ra là cần phân biệt rõ Track/ID nội bộ của CVAT với `gid` chung của nhóm, đồng thời kiểm tra kỹ trạng thái Occluded và Outside.
