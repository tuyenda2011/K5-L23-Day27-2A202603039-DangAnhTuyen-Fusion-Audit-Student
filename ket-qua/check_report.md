# Bảng đúng/sai của bộ kiểm tra · Day 27

**P3: Lê Trung Tá — 2A202603213. Bản T3 đang hoàn thiện, chưa khóa ngưỡng.**

Số cờ lấy từ `flags_01..04.csv` đã cung cấp (12 cờ). Cập nhật theo bàn giao soi CVAT của P5 – Đặng Anh Tuyền (sequence_04, frame 5, cam01): 2 cờ đã xem, cả hai đúng. Đã đối chiếu `git show origin/main:ket-qua/flags_04.csv` tại mốc `2bf3648`: cả hai dòng P5 đã là `checked=yes, correct=yes` (commit đồng bộ P2 `7298d53`). P3 chưa trực tiếp xem ảnh; các phát hiện dưới đây là kết quả P5 bàn giao. P1 – Nguyễn Thanh Quang thông báo hoàn thành T1/T2 và push báo cáo lên main (commit `8414dc2`, chưa xác minh độc lập); hai cờ seq01 có thêm bằng chứng định lượng nhưng chưa xác nhận trực quan đầy đủ. 10 cờ còn lại chưa kiểm chứng; không xem 0/0 là precision bằng 0%.

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | 0 | 0 | 0 | Chưa kiểm (0/0, không xác định) | cam03, frame 8–19, 1.10°; P1/P3 có bằng chứng residual, nghi SNS; chưa xác nhận CVAT. |
| moving_only | sequence_03 | 1 | 0 | 0 | 0 | Chưa kiểm (0/0, không xác định) | cam05, frame 0–9, 9.7 px theo rule; có bằng chứng residual, chưa xác nhận CVAT. |
| size_plausible | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | Track 5, frame 5, cam01: P5 xác nhận hộp dài sai (LBL). |
| size_drift | sequence_01 | 1 | 0 | 0 | 0 | Chưa kiểm (0/0, không xác định) | Track 3, frame 10–19: P1 đo 4.352 → 5.440 m (+25%); nghi LBL; chưa xác nhận CVAT. |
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
- Nhật ký: ghi 2 dòng theo hai track trong bàn giao P5 (cùng frame 5/cam01). Có 2 lượt đã ghi trong quỹ 30; 28 là phần chưa được ghi nhận, không phải quỹ còn lại đã xác minh; sequence_04 dùng 2/10 và mỗi track 1/3. Nếu P5 xác nhận chỉ có một lượt mở ảnh dùng chung, cần thống nhất cách tính theo quy tắc coach trước khi chốt quỹ.
- Đã xác nhận hai dòng `flags_04.csv` trên origin/main có `checked=yes`, `correct=yes`; không cần sửa lại.

## Bàn giao phân tích sequence_01 – P1 (Nguyễn Thanh Quang)

P1 thông báo đã hoàn thành T1/T2, bổ sung bảng residual 12 nhóm camera và báo cáo cá nhân trên main, commit `8414dc2`. Đây là thông tin bàn giao, chưa đối chiếu trực tiếp commit hoặc mã tính residual của P1.

| Camera / khoảng frame | Xe đỗ P1 (px) | Xe chạy P1 (px) | Xe đỗ P3 (px) | Xe chạy P3 (px) |
| --- | ---: | ---: | ---: | ---: |
| cam03 / 0–7 | 1.622 | 3.092 | 1.37 | 2.89 |
| cam03 / 8–19 | 18.779 | 20.410 | 18.71 | 20.53 |

- `calib_step`: 1.10° > 0.5°, frame 8–19. Theo P1, residual xe đỗ tăng 17.157 px, xe chạy tăng 17.318 px; theo P3, tăng 17.34 và 17.64 px. Hai bộ số liệu cùng ủng hộ nghi vấn calibration (SNS). P1 xác nhận đã tái lập median gộp của P3 (1.371/2.889 → 18.707/20.528 px, N=32/32 → 48/37); P1 dùng median theo frame, P3 dùng median trên toàn bộ cặp hợp lệ trong khoảng frame. Giữ nguyên các số làm tròn trong bảng, không trộn hai phương pháp.
- `size_drift`: track 3, frame 10–19, chiều dài tăng từ 4.352 lên 5.440 m (+1.088 m, +25%), vượt ngưỡng lệch 10% của rule. Nghi lỗi nhãn LBL.
- P1 xác nhận chưa có đủ bằng chứng trực quan. Giữ trống `checked` và `correct` cho cả hai cờ; không tăng số cờ đã xem hay precision.
- P1 có sáu bản ghi chuẩn bị kiểm định (pending) trong `local/P1_final_findings.csv` trên máy P1; không phải sáu lượt đã mở. Chưa xác nhận lượt dự phòng. Chưa nhận sáu dòng chi tiết hoặc lịch sử mở ảnh khi sửa/đối chiếu track 3. Không thêm dòng audit giả định; yêu cầu P1 gửi từng lượt thực tế (frame, track_id, camera, reason, finding), kể cả lượt đã mở nhưng chưa đủ để kết luận. Lượt làm quen T1 frame 0 không tính quỹ theo tài liệu lab.
- Quỹ chính thức đang ghi 2/30 lượt của P5. Tổng lượt thực tế đã dùng và quỹ còn lại chưa xác định do thiếu lịch sử P1 và các thành viên khác; 28 chỉ là phần chưa ghi trong nhật ký. Đề xuất P1 tối đa 6 lượt: 4 lượt calibration (một xe đỗ và một xe chạy tại frame 7, 8 trên cam03; track 4 và 7 là ứng viên), 2 lượt size_drift (track 3, frame 9, 10, camera nhìn rõ). Chỉ ghi những lượt thực tế; kiểm tra hạn mức 3/track và 10/sequence trước khi mở.

## Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó

Cả bốn sequence đều có cờ tự động (2, 2, 6, 2). Sequence_04 có hai cờ đúng đã được P5 xác nhận. Chưa đủ bằng chứng kết luận sequence_01–03 sạch hay có lỗi thật; không có sequence nào được xác nhận sạch. Chưa ghi nhận điều chỉnh ngưỡng do P3 thực hiện; `thresholds.yaml` của P1 đang ở trạng thái chưa khóa. Theo bàn giao mới của P1, ba bước support drop tương ứng hai cờ và bốn đỉnh gia tốc tương ứng hai cờ. Không còn coi đây là mâu thuẫn đếm cờ; chưa kiểm tra độc lập mã luật mở rộng. P1 yêu cầu giữ nguyên YAML.

## Phân biệt đồng bộ và calibration

Kết quả từ `load_context` với dữ liệu practice và bộ ngưỡng của nhóm. N là số cặp hình chiếu–detection được giữ, không phải số lượt mở ảnh. P3 gộp tất cả residual hợp lệ của từng nhóm trong khoảng frame rồi lấy median; P1 lấy median theo frame rồi tổng hợp theo đoạn. P1 đã tái lập số P3 với ba chữ số thập phân (1.371/2.889 → 18.707/20.528 px); bảng giữ nguyên số làm tròn hai chữ số.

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

Thống kê gộp frame 0–19 của từng sequence từ `local/P3_camera_residuals.csv`, sử dụng `load_context` và bộ ngưỡng practice hiện tại. N là số cặp hình chiếu–detection được giữ, không phải số ảnh mở. Gap = median xe chạy − median xe đỗ, đơn vị px. Độ phủ ở đây là N cặp giữ được / tổng cuboid-frame của nhóm tốc độ trên sequence cho mỗi camera (xe đỗ: speed_ms ≤ 1; xe chạy: > 1). Mẫu số lấy từ 4 bảng track_health; mỗi camera có 120/80 cơ hội đỗ/chạy ở seq01–03, 128/80 ở seq04 (gồm track 90 có 8 frame). Đây là độ phủ trên toàn bộ cơ hội track-frame, không phải tỷ lệ match trong vùng nhìn camera; gồm cả đối tượng ngoài vùng nhìn và không có detection. Chưa có mẫu số chỉ tính hình chiếu hợp lệ trong FOV.

| Sequence | Camera | Xe đỗ (px) | N đỗ / cơ hội (% phủ) | Xe chạy (px) | N chạy / cơ hội (% phủ) | Gap (px) |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | cam01 | 2.41 | 120/120 (100.0%) | 2.01 | 69/80 (86.2%) | -0.40 |
| sequence_01 | cam03 | 15.84 | 80/120 (66.7%) | 13.28 | 69/80 (86.2%) | -2.56 |
| sequence_01 | cam05 | 2.44 | 100/120 (83.3%) | 2.15 | 60/80 (75.0%) | -0.29 |
| sequence_02 | cam01 | 1.70 | 100/120 (83.3%) | 2.31 | 70/80 (87.5%) | +0.61 |
| sequence_02 | cam03 | 1.60 | 60/120 (50.0%) | 3.06 | 71/80 (88.8%) | +1.46 |
| sequence_02 | cam05 | 2.07 | 80/120 (66.7%) | 2.50 | 60/80 (75.0%) | +0.43 |
| sequence_03 | cam01 | 2.19 | 120/120 (100.0%) | 1.71 | 69/80 (86.2%) | -0.48 |
| sequence_03 | cam03 | 2.05 | 80/120 (66.7%) | 2.23 | 69/80 (86.2%) | +0.18 |
| sequence_03 | cam05 | 2.08 | 100/120 (83.3%) | 9.59 | 61/80 (76.2%) | +7.51 |
| sequence_04 | cam01 | 2.58 | 120/128 (93.8%) | 2.09 | 76/80 (95.0%) | -0.49 |
| sequence_04 | cam03 | 1.79 | 60/128 (46.9%) | 2.92 | 76/80 (95.0%) | +1.13 |
| sequence_04 | cam05 | 3.08 | 80/128 (62.5%) | 2.31 | 63/80 (78.8%) | -0.77 |

- Tổng: 12/12 nhóm camera có dữ liệu cho cả hai nhóm chuyển động. 1,913/2,424 cơ hội track-frame-camera có residual (78.9%): xe đỗ 1,100/1,464 (75.1%), xe chạy 813/960 (84.7%). Các số N và mẫu số không phải quỹ mở ảnh.
- Seq01/cam03: cả hai nhóm có residual cao (15.84 và 13.28 px), trong khi cam01/cam05 của cùng sequence có median 2.01–2.44 px. Kết hợp phân tích theo khoảng frame ở trên, nghi calibration từ frame 8.
- Seq03/cam05: xe đỗ 2.08 px, xe chạy 9.59 px, gap +7.51 px; phù hợp dấu hiệu nghi đồng bộ. Giá trị gap gộp không đồng nhất với median gap theo frame của rule `moving_only`.
- Mười tổ hợp còn lại có median 1.60–3.08 px; không có dấu hiệu nổi bật tương tự trên thống kê gộp. Không kết luận các sequence sạch hoặc tất cả frame đều tốt.
- Hai luật mở rộng đã xuất hiện trong flags: `lidar_support_drop` (2 cờ) và `abrupt_acceleration` (2 cờ). Chưa xác nhận đúng/sai bằng CVAT; chưa đánh giá mã triển khai hai luật mở rộng.

## Nhánh C

Recall: chưa xác định (chưa có tập lỗi được nhóm xác nhận; chỉ tính nếu thực hiện nhánh C).

## Đối chiếu quỹ mở ảnh – P1 (pending)

Theo RULES.md và TEAM.md, quỹ gắn với track_id, mỗi lượt một dòng; xem lại ảnh đã mở không tốn thêm. Đề xuất đối chiếu bằng khóa (seq, frame, cam, track_id), không tính reviewer/reason/rule như một lượt mới nếu chỉ xem lại cùng ảnh cho cùng track. Hai track trên cùng frame/camera là hai khóa track khác nhau; tạm đếm riêng theo quy định gắn track_id, hỏi coach nếu có cách tính ảnh dùng chung khác. Không xóa lịch sử khi cập nhật finding; nếu track3 chỉ sửa thông tin bản ghi thì giữ khóa gốc; nếu đổi track/frame/camera, đối chiếu ảnh thực tế đã mở trước khi tính lượt. Nếu sửa cuboid thực tế, ghi rõ lịch sử trước/sau và báo nhóm/coach, không dùng nhãn đã sửa thay thế bằng chứng audit gốc.

- Đã ghi: P5 2 lượt, seq04 2/10, track5 1/3, track90 1/3; nhóm 2/30. P1: chưa có lượt trong log chính thức, 6 dòng kế hoạch pending; số lượt thực tế chưa xác định. Không suy diễn pending là sáu lượt mới.
- Nếu cả sáu bản ghi đều là lượt T3 hợp lệ, khác khóa và không trùng lượt đã mở: P1 6/6 (quỹ phân bổ), seq01 6/10, nhóm 8/30, còn 22 theo kịch bản giả định không có bất kỳ lượt phát sinh nào khác. Chưa xác định số lượt từng track P1 khi chưa nhận chi tiết. Không sử dụng thêm lượt dự phòng P1 trước khi đối chiếu.
- Yêu cầu P1 gửi sáu dòng seq/frame/track_id/cam/reviewer/reason/finding và chỉ rõ lượt T1, lượt xem lại, các thay đổi track3, ảnh chung nhiều track, kết luận từng cờ nếu có. P3 kiểm giới hạn 3/track/sequence, 10/sequence, 30/nhóm trước khi cập nhật audit_log.csv. Pending không đồng nghĩa cờ sai/đúng; chỉ cập nhật precision khi có kết luận kiểm chứng.

## Bổ sung đối chiếu bàn giao P1/P2 từ origin/main (14/12/2026)

Nguồn: báo cáo P1 tại `82e9648`, báo cáo P2 tại `2bf3648`, và nội dung `audit_log.csv`/flags trên origin/main do P3 đọc qua Git. Đây là kết quả bàn giao số liệu, không phải lượt soi của P3.

### P1 — metadata calibration và phân biệt nhãn gốc/sau sửa

- Cam03, frame 8: theo P1, ma trận `cam_to_velo` thay đổi góc quay tương đối khoảng 0.900000°, translation không đổi; cam01/cam05 không đổi. Góc thay đổi ma trận 0.9° khác góc residual tương đương 1.102838° của cờ. Track 4 tại frame 7→8 có residual 1.194→18.973 px; track 7 có 3.030→23.638 px. Tăng mức hỗ trợ số cho SNS, chưa xác nhận bằng mắt và chưa loại trừ sync đồng thời.
- P1 báo task40/job44 có 20 frame, 10 track, 200 cuboid; 10 cuboid track 3 frame 10–19 đã được sửa so với nhãn gốc. Frame 9: L=4.351687 m; frame 10 nhãn gốc L=5.439609 m, sau sửa L=4.443421 m, W=2.015017 m. Max drift toàn track gốc 25%, sau sửa 9.403%; max CV gốc 0.111111, sau sửa 0.025931. Frame 10 có 352 điểm ở cả hai hộp, không tự chứng minh fit. Không dùng bản đã sửa thay bằng chứng của nhãn gốc; không chạy lại flags practice trên bản sửa.
- Sáu dòng `local/P1_final_findings.csv` là kế hoạch pending: cam03 frame 7/8 × track 4/7; cam01 frame 9/10 × track 3. Đây là bốn vị trí ảnh và sáu khóa track, không phải sáu lượt đã xác nhận. Cần P1 bàn giao lịch sử thực tế, phân biệt T1 miễn quỹ, xem lại, ảnh dùng chung và thao tác trước/sau sửa. Không suy số lượt từ số cuboid sửa; chưa cấp lượt bổ sung.

### P2 — lidar_support_drop, sequence_02

| Track | Frame | Điểm LiDAR / median 3 frame trước | Giảm | Residual cam01/cam03/cam05 (px) |
| --- | ---: | ---: | ---: | --- |
| 7 | 18 | 348/486 | 28.4% | 4.03/3.87/3.45 |
| 7 | 19 | 362/474 | 23.6% | 3.13/3.29/2.35 |
| 9 | 19 | 366/469 | 22.0% | 1.63/0.88/1.21 |

Theo P2, kích thước/yaw ổn định; tốc độ từng bước track 7 khoảng 13.10–13.12 m/s, track 9 khoảng 11.25 m/s. Ba bước vượt ngưỡng 20% gộp thành hai cờ; không tự suy lỗi nhãn từ mức giảm điểm. Ưu tiên cam01 frame 19 cho cả hai track rồi frame 18 track 7, nếu còn quỹ đã đối chiếu. Cần kiểm che khuất, fit và cụm điểm trước khi kết luận đúng/sai; giữ trống checked/correct. Chưa có cờ sai được xác nhận cho slide 2.

### Độ phủ gộp theo camera

| Seq/camera | Cặp ghép/cơ hội | Độ phủ |
| --- | ---: | ---: |
| 01/cam01 | 189/200 | 94.5% |
| 01/cam03 | 149/200 | 74.5% |
| 01/cam05 | 160/200 | 80.0% |
| 02/cam01 | 170/200 | 85.0% |
| 02/cam03 | 131/200 | 65.5% |
| 02/cam05 | 140/200 | 70.0% |
| 03/cam01 | 189/200 | 94.5% |
| 03/cam03 | 149/200 | 74.5% |
| 03/cam05 | 161/200 | 80.5% |
| 04/cam01 | 196/208 | 94.2% |
| 04/cam03 | 136/208 | 65.4% |
| 04/cam05 | 143/208 | 68.8% |
| **Tổng** | **1913/2424** | **78.9%** |

Theo bảng P1, cả hai nhóm xe có mẫu tại 20/20 frame của mỗi tổ hợp. Mẫu số vẫn bao gồm cuboid-frame ngoài FOV. Giữ nguyên bảng độ phủ phân nhóm và median P3 ở trên. N không phải lượt mở ảnh.

Trạng thái: audit log chính thức vẫn 2 dòng P5, precision practice 2/2 trên 12 cờ, 10 cờ chưa xác nhận. Chưa đủ thông tin chốt quỹ thực tế. Giữ nguyên YAML và chưa kiểm định hold-out.

## Việc cần hoàn thiện trước lock-d27

- Đã tiếp nhận bàn giao P5 và ghi 2 dòng audit_log.csv. P1 đã bàn giao số liệu seq01 và xác định tệp local chứa 6 dòng kế hoạch pending, nhưng chưa gửi lịch sử mở ảnh thực tế hoặc xác nhận trực quan đầy đủ; P1/P2/P4 tiếp tục gửi từng lượt mở ảnh thực tế cho P3 (tối đa 30 lượt nhóm, 10/sequence, 3/track trong sequence).
- P2 đã đồng bộ checked/correct cho hai cờ sequence_04 trên main; cập nhật các cờ còn lại sau khi có bằng chứng; P3 tiếp tục cập nhật precision và nhận xét ngưỡng.
- P1 xác nhận ngưỡng chính thức, P2 chạy checkpoint flags và khóa theo quy trình. Không chạy hold-out trước tag lock-d27.
