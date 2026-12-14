# Bảng đúng/sai của bộ kiểm tra · Day 27

**P3: Lê Trung Tá — 2A202603213. Bản T3 đang hoàn thiện, chưa khóa ngưỡng.**

Số cờ lấy từ `flags_01..04.csv` đã cung cấp (12 cờ). Cập nhật theo bàn giao soi CVAT của P5 – Đặng Anh Tuyền (sequence_04, frame 5, cam01): 2 cờ đã xem, cả hai đúng. Bản flags gửi trước đó còn trống checked/correct; P2 cần đồng bộ hai dòng tương ứng thành yes/yes. P3 chưa trực tiếp xem ảnh; các phát hiện dưới đây là kết quả P5 bàn giao. 10 cờ còn lại chưa kiểm chứng; không xem 0/0 là precision bằng 0%.

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | 0 | 0 | 0 | Chưa kiểm (0/0, không xác định) | cam03, frame 8–19, 1.10°; có bằng chứng residual, chưa xác nhận CVAT. |
| moving_only | sequence_03 | 1 | 0 | 0 | 0 | Chưa kiểm (0/0, không xác định) | cam05, frame 0–9, 9.7 px theo rule; có bằng chứng residual, chưa xác nhận CVAT. |
| size_plausible | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | Track 5, frame 5, cam01: P5 xác nhận hộp dài sai (LBL). |
| size_drift | sequence_01 | 1 | 0 | 0 | 0 | Chưa kiểm (0/0, không xác định) | Track 3, frame 10–19, 25%; chưa kiểm. |
| yaw_flip | sequence_03 | 1 | 0 | 0 | 0 | Chưa kiểm (0/0, không xác định) | Track 2, frame 6–9; health ghi 180°; chưa kiểm. |
| implied_speed | sequence_03 | 2 | 0 | 0 | 0 | Chưa kiểm (0/0, không xác định) | Track 4 và 6, frame 11–12, 84 m/s; chưa kiểm. |
| no_support | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | Track 90, frame 5, cam01: P5 xác nhận ghost box (LBL/MDL). |
| lidar_support_drop | sequence_02 | 2 | 0 | 0 | 0 | Chưa kiểm (0/0, không xác định) | Track 7 và 9, giảm 28% và 22%; chưa kiểm. |
| abrupt_acceleration | sequence_03 | 2 | 0 | 0 | 0 | Chưa kiểm (0/0, không xác định) | Track 4 và 6, 849.8 và 844.1 m/s²; chưa kiểm. |
| **Tổng** | 01–04 | **12** | **2** | **2** | **0** | **2/2** | Còn 10 cờ chưa kiểm; chưa có cờ sai được xác nhận. |

## Kết quả soi CVAT sequence_04 – P5 (Đặng Anh Tuyền)

| Cờ | Frame / Camera / Track | Bằng chứng bàn giao | Kết luận |
| --- | --- | --- | --- |
| size_plausible | 5 / cam01 / 5 | Car: l=9.50 m, w=1.77 m, h=1.50 m. Điểm LiDAR tập trung ở [-2.85, +2.85] m (khoảng 5.70 m), hai đầu hộp rỗng. Hộp chiếu rộng 155.5 px, xe thật rộng 107.7 px. | Đúng; LBL. |
| no_support | 5 / cam01 / 90 | Cờ dưới 10 điểm ở frame 4–11, thiếu median_residual_px. P5 báo không có xe thật trên ảnh, không có detection 2D gần trong bán kính 158.9 px, chỉ có nhiễu mặt đất. | Đúng; ghost box, LBL/MDL (chưa tách nguyên nhân gốc). |

- Track 5: hộp chiếu thừa 47.8 px, tương đương khoảng 44.4% so với chiều rộng ảnh xe mà P5 đo. Các số đo trên ảnh và LiDAR không phải cùng một đại lượng; không suy ra chiều dài thật chính xác từ chúng.
- Hai kết quả ủng hộ giữ ngưỡng `car_size_range.l` [3.0, 6.0], `min_points: 10` và `no_support_frames: 3` ở giai đoạn hiện tại, nhưng mẫu mỗi luật chỉ 1 cờ; chưa đánh giá được khả năng bỏ sót lỗi.
- Precision tạm thời 2/2 trên 2 cờ đã xem, không đại diện cả 12 cờ. Chưa có ví dụ cờ sai để làm slide 2.
- Nhật ký: ghi 2 dòng theo hai track trong bàn giao P5 (cùng frame 5/cam01). Tạm tính 2 lượt trong quỹ 30, còn 28; sequence_04 dùng 2/10 và mỗi track 1/3. Nếu P5 xác nhận chỉ có một lượt mở ảnh dùng chung, cần thống nhất cách tính theo quy tắc coach trước khi chốt quỹ.
- P2 cập nhật `flags_04.csv`: cả hai dòng `checked=yes`, `correct=yes`. Chưa xác nhận P2 đã lưu/push thay đổi.

## Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó

Cả bốn sequence đều có cờ tự động (2, 2, 6, 2). Sequence_04 có hai cờ đúng đã được P5 xác nhận. Chưa đủ bằng chứng kết luận sequence_01–03 sạch hay có lỗi thật; không có sequence nào được xác nhận sạch. Chưa ghi nhận điều chỉnh ngưỡng do P3 thực hiện; `thresholds.yaml` của P1 đang ở trạng thái chưa khóa. P1/P2 cần đối chiếu số sự kiện support drop và acceleration trong chú thích ngưỡng với số cờ xuất ra.

## Phân biệt đồng bộ và calibration

Kết quả từ `load_context` với dữ liệu practice và bộ ngưỡng của nhóm. N là số cặp hình chiếu–detection được giữ, không phải số lượt mở ảnh.

| Sequence | Camera | Frame | Xe đỗ (median px) | N | Xe chạy (median px) | N | Chênh lệch (px) |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | cam03 | 0–7 | 1.37 | 32 | 2.89 | 32 | 1.52 |
| sequence_01 | cam03 | 8–19 | 18.71 | 48 | 20.53 | 37 | 1.82 |
| sequence_03 | cam05 | 0–9 | 1.93 | 50 | 12.48 | 35 | 10.55 |
| sequence_03 | cam05 | 10–19 | 2.13 | 50 | 4.98 | 26 | 2.85 |

- Calibration: sequence_01, cam03, frame 8–19. Xe đỗ track 4 tăng từ 1.14 lên 18.85 px; xe chạy track 7 tăng từ 2.78 lên 21.70 px. Trung vị gộp tăng 17.34 px ở xe đỗ và 17.64 px ở xe chạy. Cờ calib_step báo 1.10°, vượt ngưỡng 0.5°. Nghi calibration, mã SNS; chờ P1 xác nhận CVAT.
- Đồng bộ: sequence_03, cam05, frame 0–9. Xe đỗ track 3 có median 1.65 px ở cả hai khoảng; xe chạy track 7 có median 10.87 px ở frame 0–9, giảm còn 4.99 px ở frame 10–19. Nghi đồng bộ, mã SNS hoặc PRC; chờ P4 xác nhận CVAT.
- Cờ moving_only báo 9.7 px (median gap theo frame); 10.55 px là hiệu hai median gộp, không phải cùng thống kê.
- Giới hạn: residual là kết quả ghép detection gần nhất có cổng 120 px, không phải ground truth. Track 10 (79.82 px, frame 0–9) và track 8 (81.63 px, frame 10–19) trên cam05 cần kiểm tra liên kết 2D–3D. Chưa dùng chúng làm bằng chứng xác nhận lỗi.
- Các số liệu trên chưa thay thế nhật ký mở ảnh. Chỉ cập nhật checked/correct và precision khi có xác nhận thực tế.

## Nhánh B – Độ lệch trung vị xe đỗ / xe chạy theo từng camera

Thống kê gộp frame 0–19 của từng sequence từ `local/P3_camera_residuals.csv`, sử dụng `load_context` và bộ ngưỡng practice hiện tại. N là số cặp hình chiếu–detection được giữ, không phải số ảnh mở. Gap = median xe chạy − median xe đỗ, đơn vị px.

| Sequence | Camera | Xe đỗ (px) | N đỗ | Xe chạy (px) | N chạy | Gap (px) |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | cam01 | 2.41 | 120 | 2.01 | 69 | -0.40 |
| sequence_01 | cam03 | 15.84 | 80 | 13.28 | 69 | -2.56 |
| sequence_01 | cam05 | 2.44 | 100 | 2.15 | 60 | -0.29 |
| sequence_02 | cam01 | 1.70 | 100 | 2.31 | 70 | +0.61 |
| sequence_02 | cam03 | 1.60 | 60 | 3.06 | 71 | +1.46 |
| sequence_02 | cam05 | 2.07 | 80 | 2.50 | 60 | +0.43 |
| sequence_03 | cam01 | 2.19 | 120 | 1.71 | 69 | -0.48 |
| sequence_03 | cam03 | 2.05 | 80 | 2.23 | 69 | +0.18 |
| sequence_03 | cam05 | 2.08 | 100 | 9.59 | 61 | +7.51 |
| sequence_04 | cam01 | 2.58 | 120 | 2.09 | 76 | -0.49 |
| sequence_04 | cam03 | 1.79 | 60 | 2.92 | 76 | +1.13 |
| sequence_04 | cam05 | 3.08 | 80 | 2.31 | 63 | -0.77 |

- Seq01/cam03: cả hai nhóm có residual cao (15.84 và 13.28 px), trong khi cam01/cam05 của cùng sequence có median 2.01–2.44 px. Kết hợp phân tích theo khoảng frame ở trên, nghi calibration từ frame 8.
- Seq03/cam05: xe đỗ 2.08 px, xe chạy 9.59 px, gap +7.51 px; phù hợp dấu hiệu nghi đồng bộ. Giá trị gap gộp không đồng nhất với median gap theo frame của rule `moving_only`.
- Mười tổ hợp còn lại có median 1.60–3.08 px; không có dấu hiệu nổi bật tương tự trên thống kê gộp. Không kết luận các sequence sạch hoặc tất cả frame đều tốt.
- Hai luật mở rộng đã xuất hiện trong flags: `lidar_support_drop` (2 cờ) và `abrupt_acceleration` (2 cờ). Chưa xác nhận đúng/sai bằng CVAT; chưa đánh giá mã triển khai hai luật mở rộng.

## Nhánh C

Recall: chưa xác định (chưa có tập lỗi được nhóm xác nhận; chỉ tính nếu thực hiện nhánh C).

## Việc cần hoàn thiện trước lock-d27

- Đã tiếp nhận bàn giao P5 và ghi 2 dòng audit_log.csv. P1/P2/P4 tiếp tục gửi từng lượt mở ảnh thực tế cho P3 (tối đa 30 lượt nhóm, 10/sequence, 3/track trong sequence).
- P2 đồng bộ checked/correct cho hai cờ sequence_04 và cập nhật các cờ còn lại sau khi có bằng chứng; P3 tiếp tục cập nhật precision và nhận xét ngưỡng.
- P1 xác nhận ngưỡng chính thức, P2 chạy checkpoint flags và khóa theo quy trình. Không chạy hold-out trước tag lock-d27.
