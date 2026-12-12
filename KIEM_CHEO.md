# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| P1 | 1 (Văn) → 1 (Văn) | 0–4 | 4 Pedestrian phía sau xe ghi hình, ví dụ (−6.4, −4.7), (−17.0, −5.0) ở frame 0 | Thấy trên LiDAR nhưng không có trong camera (QUYET_DINH #1) | Có: xoá 20 khối, Văn sửa trên bản ghép |
| P1 | 1 (Văn) → 2 (Đức) | 4–9 | Xe thùng (37.5, 3.5) frame 4–7 | Khác lớp Car / Van ở frame gối 4 (QUYET_DINH #2) | Có: đổi Car → Van 6 khối, Văn sửa trên bản ghép |
| P1 | 1 (Văn) → 2 (Đức) | 9 | 3 Pedestrian (14.8, −6.7), (14.9, −7.4), (14.2, −8.3) | Thiếu so với khúc 3 ở frame gối 9 | Có: thêm 3 khối (và 1 khối (12.7, −8.3) ở frame 4), Văn sửa trên bản ghép |
| P1 | 1 (Văn) → 2 (Đức) | 4–9 | Pedestrian, ví dụ (34.9, −4.7), (13.3, −7.5) ở frame 4 | Kích thước lệch > 15% so với khúc kề | Có: chỉnh 9 khối, Văn sửa trên bản ghép |
| P1 | 1 (Văn) → 3 (Giang) | 9–15 | Pedestrian phía sau xe ghi hình, ví dụ (−19.8, −4.4), (−9.7, −4.8) ở frame 9 | Thấy trên LiDAR nhưng không có trong camera (QUYET_DINH #1) | Có: xoá 55 khối, Văn sửa trên bản ghép |
| P1 | 1 (Văn) → 3 (Giang) | 9–10 | Xe thùng (33.0, 3.6) | Khác lớp Car / Van (QUYET_DINH #2) | Có: đổi Car → Van 2 khối, Văn sửa trên bản ghép |
| P1 | 1 (Văn) → 3 (Giang) | 9–15 | Pedestrian, ví dụ (23.1, 7.9), (14.7, −6.0) ở frame 9 | Kích thước lệch > 15% so với khúc kề | Có: chỉnh 15 khối, Văn sửa trên bản ghép |
| P1 | 1 (Văn) → 4 (Hoà) | 15–24 | Nhiều khối, ví dụ Car (15.5, 6.3), Cyclist (14.0, 4.1) ở frame 15; Pedestrian (29.4, −3.0) ở frame 18 | Lệch với khúc 3 ở frame gối 15 và lệch kích thước người đi bộ | Có: Hoà tự sửa khúc của mình (xoá 70, thêm 24 khối). Còn 13 dòng ở frame 15 trong khac_biet_p1.csv, bản ghép dùng frame 15 của khúc 3 |
| P2 | 1 (Văn) → cả chuỗi | 5–24 | Car (39.7, 6.1), Pedestrian (22.1, 8.6) và (22.2, 8.0) | Còn là Shape chưa gộp, thiếu gid; khối frame 24 gán nhầm gid 1 | Có: gộp thành gid 15, 16, 17 và sửa gid frame 24 |
