# Báo cáo cá nhân — NguyenThanhQuang-2A202603083

Trạng thái: **PARTIAL**, cập nhật14/12/2026 (GMT+7). Đây là hồ sơ đóng góp đã làm và phần còn chờ xác nhận; chưa phải tuyên bố hoàn tất kiểm định hay điểm coach.

## 1. Thông tin thành viên

- Họ tên: Nguyễn Thanh Quang.
- MSSV: 2A202603083.
- Email: 26ai.quangnt@vinuni.edu.vn.
- Bí danh & vai trò: P1 — Trưởng guideline, phụ trách CVAT sequence_01, ngưỡng và soát nội dung slide1; nhóm DangAnhTuyen, lớpL23, bàiB theo TEAM.md.

## 2. Phần việc phụ trách và đóng góp cụ thể

Đã chuẩn bị môi trường Python3.11.9, kiểm phụ thuộc, đăng nhập CVAT local, đóng gói sequence01 ngoài repo. CVAT nâng từ2.74.1 lên2.85.0 bằng bản sao7 volume đã cold-backup/kiểm tra; volume gốc giữ nguyên. Task40/job44 (D27-DANGANHTUYEN-seq01) có20 frame,10 track,200 cuboid; API đối chiếu tọa độ, track_id và60 bộ calibration đúng nguồn, không có track trùng. Link local: http://localhost:8080/tasks/40/jobs/44.

Đã phân tích sequence01–04, tổng41 track,80 frame,808 cuboid-frame; health nháp và nghiên cứu trong local/, không ghi đè phần P2. Có4 cấu hình so sánh và45 giá trị độ nhạy trên4 sequence. Đề xuất P1 trong ket-qua/thresholds.yaml giữ sáu ngưỡng3 /0,05 /120 /50 /3 /6; calib_deg=0,5 cố định. Chưa có taglock-d27, không đọc/chạy sequence05.

| Ngưỡng | Giá trị | Số liệu thực nghiệm làm căn cứ |
| --- | ---: | --- |
| calib_min_frames | 3 | 240 camera-frame có đoạn vượt0,5° dài12 frame, seq01 cam03,8–19 |
| size_cv | 0,05 | HealthCV P95=0,0208 trên41 track; độ lệch L/W/H so median3 frame đầu tối đa4,352% ngoài track3 seq01, còn track này25% |
| yaw_jump_deg | 120 | 40/41 track có maxyaw0°,1/41 đạt180° |
| v_max_car_ms | 50 | 767 bước có P99=13,623 m/s; hai bước84,444/84,458 m/s |
| no_support_frames | 3 | Seq04 track90,4–11 có0 điểm×8 frame;800 hộp-frame còn lại >=336 điểm |
| moving_px | 6 | Gap camera-frame P95=4,470 px; seq03 cam05,0–9 có median gap9,665 px |

Mặc định8 cờ (2/0/4/2), siết10, nới8; nới thay biên sync dù tổng không đổi. Giữ mặc định để tránh chọn theo số cờ khi chưa có ground truth. Mỗi lý do định lượng ở cùng dòng YAML. Health size_cv là max(std/mean) toàn track; điều kiện size_drift lại là max(abs(dim−median3đầu)/median3đầu)>2*size_cv. Không dùng hai giá trị như cùng phép đo.

- Một cờ đã xem trên CVAT: **chưa xác nhận cờ**. Hai ứng viên sequence01 là cam03 frame8–19 (1,10° tương đương residual) và track3 frame10–19 (kích thước tăng25%). Đã chuẩn bị queue số/liên kết, chưa gán checked/correct.
- T1: người dùng xác nhận frame0, track4 xe đỗ (median0,36 m/s), track7 xe chạy (13,05 m/s), sau đó xác nhận rõ "Cả ba nguồn khớp trên cả ba camera" cam01/03/05. Đã ghi xác nhận của người dùng vào TEAM.md; AI không xem ảnh. T1 không phải xác nhận hai cờ ở các frame sau.
- Một lần đổi ý: chưa có trải nghiệm đổi kết luận dựa trên cờ đã soi; không dựng tình huống để điền. Phân tích có lưu cả phương án siết/nới và lý do giữ mặc định, không coi đó là một lần xác nhận sai rồi sửa.
- Dấu hiệu phân biệt calibration/đồng bộ: cùng camera/đoạn, so nhóm xe đỗ và xe chạy, có đối chứng trước/sau. Seq01 cam03: median của median frame nhóm đỗ/chạy tăng1,623/3,092 px ởframe0–7 lên18,779/20,410 px ởframe8–19, gợi ý SNS calibration. Seq03 cam05 frame0–9 có2,061/12,619 px, gợi ý đồng bộ SNS/PRC. Chưa kết luận nguyên nhân chỉ từ thống kê hoặc nearest detection.

## 3. Bằng chứng

- Chính thức thuộc P1: ket-qua/thresholds.yaml (đề xuất chưa khóa); mục T1 trong TEAM.md; báo cáo này. Không sửa audit_log.csv, flags chính thức, qc6.csv hoặc báo cáo của thành viên khác.
- Hồ sơ local để kiểm lại: P1_threshold_statistics.csv (count/quantile/IQR/MAD/outlier), P1_threshold_comparison.csv, P1_threshold_sensitivity.csv (180 trường hợp sequence), P1_camera_frame_metrics.csv, P1_support_points.csv, P1_cvat_verification.json, P1_threshold_analysis.md.
- Queue6 lượt dự kiến: cam03 frame7/8/19 track4, cam01 frame9/10/19 track3; chỉ mở khi P3 xác nhận quỹ30 toàn nhóm/10 mỗi sequence/3 mỗi track. Tự động hóa mở0 ảnh. Chưa có audit_log.csv sau pull5b8e26e, nên chưa biết ngân sách nhóm đã dùng/còn lại.
- Đã soát nội dung slide1 trong local/P1_slide01_content.md và chuẩn bị contribution cho P3/P4. Hai ruleB là phần P2 theo phân công mới nhất.
- AI hỗ trợ mã và số liệu; kiểm lại bằng source rule, CLI checker nguyên bản, PCD và phép chiếu nguyên bản, API metadata/annotation, checksum dữ liệu. Không đưa ảnh camera/CVAT vào AI. Người dùng cần tự đọc và xác nhận câu trả lời cá nhân dưới đây.

Giới hạn: thiếu bốn health/flags chính thức của P2, nhật ký/check_report P3, xác nhận trực quan các cờ và kết luận QC. Không có precision/recall hợp lệ, không tuyên bố sequence02 sạch hoặc Release. Bộ test repo có lỗi fixture do TEAM đã điền tên thật; không sửa test/checker để ép PASS. Bằng chứng sâu của bàiB cần rule/test P2 và bảng camera được P3 tích hợp.

## 4. Exit ticket (3 câu)

Các câu dưới đây là giải thích kỹ thuật chuẩn bị để cá nhân đọc và tự xác nhận, không phải trải nghiệm kiểm ảnh đã xảy ra.

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Nghi lệch đồng bộ thời gian camera–LiDAR/nhãn, mã SNS hoặc PRC. Khi lệch thời gian delta_t, vật chuyển động dịch chuyển thêm v*delta_t nên hình chiếu lệch; xe đứng yên ít chịu tác động này. 10px riêng lẻ không suy ra được delta_t nếu thiếu tốc độ ảnh và độ sâu. So nhiều track cùng camera, hướng sai lệch và timestamp để loại giả thuyết nhãn sai/ego-motion/calibration. Nếu cả nhóm đỗ và chạy cùng tăng sai lệch sau một frame thì nghi calibration hơn.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence05?**
   - Để giữ hold-out độc lập, tránh điều chỉnh theo dữ liệu kiểm tra và tạo khả năng tái lập chính xác bộ luật/ngưỡng đã dùng. P2 phải commit hồ sơ T1–T3, qua checkpoint flags và taglock-d27 trước khi coach phát hold-out; chạy05 đúng một lần với ngưỡng khóa. Không dùng hold-out để chọn lại ngưỡng, không tự di chuyển/xóa tag.
3. **Cờ implied_speed báo80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Hai giả thuyết là ID swap (ID chuyển sang xe khác) và tâm cuboid đặt sai/nhảy vị trí trên cùng xe (LBL; ghost có thể LBL/MDL). Đầu tiên kiểm delta timestamp, đơn vị mét/giây và frame mapping bằng số, vì dt sai cũng làm tốc độ giả cao. Với nhịp0,1 s,80 m/s nghĩa tâm nhảy8 m. Một ảnh mới tại frame đích, camera nhìn rõ cả vùng cũ/mới, kết hợp điểm LiDAR và tọa độ trước đó, có thể cho thấy hộp đã ôm xe khác hay rơi vào chỗ không có xe. Ảnh đơn lẻ có thể chưa đủ chứng minh danh tính; nếu cần ảnh frame trước chưa từng mở thì phải tính thêm lượt với P3. Không khẳng định một lượt luôn đủ.

Phần cần bổ sung sau thực hành: một cờ đã soi đúng/sai với finding thật sau khi P3 xác nhận ngân sách, phản ánh đổi nhận định nếu thực sự xảy ra, xác nhận Exit ticket của cá nhân. T1 đã được người dùng xác nhận khớp ở cả ba camera; trạng thái báo cáo vẫn PARTIAL vì chưa xác nhận cờ và chưa có nhật ký chính thức.
