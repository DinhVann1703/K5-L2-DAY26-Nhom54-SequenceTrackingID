# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: Nhom54
- Số thành viên: 4
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Nhóm thống nhất cách gán tại frame 0 và frame 12 trước khi tách khúc. Hai nhóm trưởng hợp ban đầu là vật trên LiDAR không xuất hiện trong ảnh camera và phân biệt xe thùng với xe tải/xe con. Nhóm chốt không gán vật thiếu trong ảnh camera, quy xe thùng kín là `Van`, đồng thời thống nhất vị trí đáy, hướng mũi khối và kích thước tham chiếu. Các quy ước được ghi trong `QUYET_DINH.md`.

Ở Phase 1, các thành viên làm việc theo khúc và kiểm tra 1 frame gối với khúc kề. Sau ghép, nhóm xử lý các bất đồng tại các frame gối, lưu bản sửa của khúc 3 làm cơ sở cho một số frame 15 và giữ nguyên bản gốc cá nhân trong thư mục `goc/`. Ở Phase 2, Văn gộp Track và cấp `gid` cho toàn chuỗi, sau đó toàn nhóm kiểm tra bằng `Color by → Instance` để bảo đảm không đổi vật qua frame nối.

## 3. Số liệu bất đồng trước và sau xử lý

Ghi số dòng trong `khac_biet_p1.csv` và `khac_biet_p2.csv` ở lần ghép đầu tiên và sau khi cả nhóm sửa xong:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 53 | 13 (đều ở frame 15; bản ghép dùng frame 15 của khúc 3) | Chỉ một người gán (Pedestrian phía sau xe ghi hình) và kích thước Pedestrian lệch > 15% |
| Phase 2 (`khac_biet_p2.csv`) | 0 | 0 | Không có (Phase 2 gộp trên một task); trước khi ghép còn 3 vật chưa gộp và 1 khối sai gid, đã sửa |

## 4. Ba ca khó nhất

1. Frame 0 và các frame liền kề: một số Pedestrian phía sau xe ghi hình chỉ xuất hiện trên LiDAR. Nhóm chốt loại 20 khối liên quan ở khúc của Văn và 55 khối ở khúc của Giang vì vật không thấy trong ảnh camera, theo quy ước trong `QUYET_DINH.md` #1.
2. Frame 4: xe thùng tại vị trí `(37.8, 3.6)` có ý kiến phân loại `Car` hoặc `Van`. Nhóm chốt `Van` vì xe thùng kín chở hàng, thống nhất trong `QUYET_DINH.md` #2 và sửa 6 khối ở Frame 4–7.
3. Frame 15 và vị trí nối giữa khúc 3 (Giang) với khúc 4 (Hoà): xuất hiện 13 dòng bất đồng sau ghép Phase 1, chủ yếu do thiếu/thêm vật và lệch kích thước. Nhóm giữ frame 15 theo khúc 3 làm bản ghép, đồng thời Hoà tự sửa khúc 15–24 bằng cách xoá 70 khối và thêm 24 khối.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

Nếu làm lại, nhóm nên chốt trước một danh sách mẫu vật khó phân biệt (xe thùng, xe cỡ nhỏ, xe có mũi thùng) và ghi thêm ảnh minh hoạ cho từng lớp. Ngoài ra, nên chụp màn hình hoặc ghi tọa độ các ca khó ngay trong hiệu chỉnh frame 0 và 12 để kiểm chéo có bằng chứng cụ thể. Tại frame gối, quy trình ghi nhận nên bắt buộc hai người xác nhận số lượng và kích thước trước khi ghép lần đầu, làm giảm thời gian xử lý bất đồng ở frame 15.
