# Báo cáo cá nhân — Nguyễn Cao Ngọc Đức

## 1. Thông tin thành viên

- Họ tên Nguyễn Cao Ngọc Đức, MSSV `2A202603178`, lớp L2.
- Email `26ai.ducncn@vinuni.edu.vn`.
- Vai trò P2, phụ trách chạy bộ kiểm tra Nhánh B và soi `sequence_02` trên CVAT.

## 2. Phần việc phụ trách và đóng góp cụ thể

Mình chuẩn bị job CVAT cho `sequence_02` và đối chiếu qua API với dữ liệu nguồn. Job có 20 frame, 10 track, 200 cuboid và đủ calibration của ba camera trên cả 20 frame. Bốn bảng sức khỏe của `sequence_01–04` có tổng cộng 41 track.

| Luật | Ngưỡng và căn cứ trên dữ liệu thực hành |
| --- | --- |
| `lidar_support_drop` | Giảm ít nhất 20% số điểm LiDAR trong cuboid so với trung vị ba frame liền trước. Ba lần giảm vượt ngưỡng đều thuộc `sequence_02`, khoảng 22–28%. Mức giảm lớn nhất ngoài `sequence_02` là 17,1%. |
| `abrupt_acceleration` | Gia tốc ngang vượt 35 m/s² qua ba frame liên tiếp. Trong 726 bộ ba frame, 722 kết quả không quá 25,8 m/s². Bốn đỉnh trên 837 m/s² đều thuộc track 4 và 6 của `sequence_03`, frame 11–12. |

- **Bàn giao `sequence_02`.** Mình đã tái lập hai cờ từ PCD bằng đúng bộ ngưỡng của nhóm. Mốc so sánh là trung vị số điểm trong ba frame liền trước.

  | Track | Frame | Điểm LiDAR trong cuboid / mốc | Mức giảm | Residual trên cam01 / cam03 / cam05 (px) |
  | --- | ---: | ---: | ---: | ---: |
  | 7 | 18 | 348 / 486 | 28,4% | 4,03 / 3,87 / 3,45 |
  | 7 | 19 | 362 / 474 | 23,6% | 3,13 / 3,29 / 2,35 |
  | 9 | 19 | 366 / 469 | 22,0% | 1,63 / 0,88 / 1,21 |

  Kích thước và yaw của hai cuboid giữ ổn định. Tốc độ từng bước ở các frame có cờ là 13,10–13,12 m/s cho track 7 và 11,25 m/s cho track 9. Phần đo xác nhận cả ba lần giảm vượt 20%, tương ứng hai cờ. Các residual dựa trên detection gần nhất.

  **Kết quả soi P2 trên CVAT.** Ở frame 18, mình thấy cuboid của cả hai track bị lệch khỏi vật thể. Ở frame 19, track 7 vẫn lệch, còn hộp của track 9 nhìn bình thường. Cờ track 7 được ghi `checked=yes, correct=yes` vì hộp lệch ở cả hai frame có cờ. Cờ track 9 được ghi `checked=yes` và để trống `correct`. Mức giảm 22,0% ở frame 19 đã được tái lập bằng số liệu. Quan sát cuboid ở frame này chưa đủ để phân biệt giảm hỗ trợ bất thường với biến động bình thường. Frame 18 của track 9 dùng làm đối chứng vì mức giảm 17,1% chưa vượt ngưỡng. Bàn giao hai cờ đã soi, trong đó một cờ đã chốt đúng và một cờ chưa đủ căn cứ kết luận.
- **Điều chỉnh cách khoanh vùng.** `sequence_02` có 0 cờ từ sáu luật nền. Khi bổ sung phép đo mức giảm LiDAR tương đối, hai track trở thành ứng viên cần soi dù số điểm trong hộp vẫn vượt xa ngưỡng thiếu điểm tuyệt đối.
- **Phân biệt calibration và đồng bộ.** So xe đỗ và xe chạy trên cùng camera. Nếu cả hai nhóm cùng lệch sau cùng một mốc, kiểm calibration trước. Nếu xe đỗ khớp còn độ lệch tăng theo tốc độ của xe chạy, kiểm đồng bộ thời gian trước.

## 3. Bằng chứng

- [Bốn bảng `track_health_01–04.csv`](../../ket-qua/) và [mã hai luật Nhánh B](../../scripts/fusion_checks_l2.py) đã được bàn giao ở commit `23ea45a`.
- [Cấu hình tám luật](../../ket-qua/thresholds.yaml) và bốn CSV cờ từ commit `4a49a42`. Chạy lại trên cấu hình P1 xác nhận cho kết quả khớp từng byte với bản CSV trước khi điền kết quả soi, lần lượt có 2, 2, 6 và 2 cờ. Mình đã điền `yes/yes` cho hai cờ P5 ở `sequence_04` theo [nhật ký P3](../../ket-qua/audit_log.csv) và hai cờ `sequence_01` theo [bàn giao của P1](2A202603083_NguyenThanhQuang.md) tại commit `4964d00`. [Hai cờ của mình ở `sequence_02`](../../ket-qua/flags_02.csv) đều đã được soi. Track 7 đã chốt đúng, còn track 9 chưa chốt `correct`. Sáu cờ `sequence_03` đang chờ xác minh.
- AI hỗ trợ mã và số liệu. Mình kiểm tra bằng ca mô phỏng có đáp án cho hai luật, đối chiếu đầu ra luật cũ với bản gốc, rồi chạy CLI trên bốn sequence thực hành.
- [Báo cáo T3 của P3](../../ket-qua/check_report.md) hiện ghi chính thức 2/2 cờ ở `sequence_04`. P3 cần tích hợp kết quả `sequence_01` và `sequence_02`, đồng thời đối chiếu lượt mở ảnh thực tế. Holdout `sequence_05` chờ hoàn tất hồ sơ T3 và tag `lock-d27` trên GitHub.

## 4. Exit ticket

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?** Nghi lệch đồng bộ thời gian camera–LiDAR. Dùng mã `SNS` nếu nguyên nhân nằm ở đồng bộ cảm biến, hoặc `PRC` nếu truy được lỗi ghép timestamp trong xử lý. Kiểm thêm xem độ lệch có tăng theo tốc độ trên cùng camera hay không.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?** Tag cố định cả bộ luật lẫn ngưỡng trước khi có kết quả kiểm tra độc lập. Chạy một lần bằng cấu hình đó để giữ giá trị đánh giá của holdout.
3. **Cờ `implied_speed` báo 80 m/s ở xe con. Hai nguyên nhân có thể là gì và mở ảnh thế nào để phân biệt?** ID có thể nhảy sang xe khác, hoặc tâm cuboid của cùng xe bị đặt lệch. Chọn frame đầu tiên sau bước nhảy, đối chiếu ảnh camera và cụm LiDAR với vị trí dự kiến theo frame trước. Nếu hộp bao một xe khác thì nghi đổi ID. Nếu hộp vẫn ở cùng xe nhưng lệch khỏi cụm điểm thì nghi lỗi vị trí cuboid.
