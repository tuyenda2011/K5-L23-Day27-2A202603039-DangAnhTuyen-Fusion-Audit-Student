# Báo cáo cá nhân — NguyenThanhQuang-2A202603083

Trạng thái **PARTIAL**, cập nhật14/12/2026 (GMT+7). T1/T2 đủ bàn giao; T3 chờ ngân sách, finding thật và nhật ký P3. Chưa có điểm coach.

## 1. Thông tin thành viên

Nguyễn Thanh Quang; MSSV2A202603083; 26ai.quangnt@vinuni.edu.vn; P1 — Trưởng guideline, CVAT sequence_01; nhóm DangAnhTuyen, lớpL23, nhánh bài B, Git ThanhQuang.

## 2. Công việc thực tế và đóng góp

Đã chuẩn bị Python3.11.9/.venv, CVAT nâng từ2.74.1 lên2.85.0 theo hồ sơ phiên trước; backup7 volume và volume gốc được giữ nguyên. Task40/job44 có20 frame,10 trackID1–10 và200 cuboid keyframe. API kiểm lại60 bộ calibration của cam01/03/05 đúng nguồn, không có track trùng; không tạo lại task, không truy xuất ảnh hoặc sửa annotation bằng AI.

T1 đã được người dùng xác nhận: sequence_01 frame0, track4 xe đỗ median0,36 m/s, track7 xe chạy13,05 m/s; ba nhân chứng khớp ở cả ba camera. TEAM.md giữ nguyên ghi nhận T1. Đây không phải xác nhận cờ ở frame sau.

Đã merge P2 health/rules23ea45a và flags4a49a42 vào ThanhQuang, giữ phần nhóm và thay đổi RULES.md có sẵn. Bốn health chính thức giống bốn bản nháp từng dòng:41 track,808 cuboid-frame. Track3 seq01 size_cv0,1111; track2 seq03 yaw180°; track5 seq04 Lmean9,5 m; track90 có8 frame. Thresholds tại44bda4e bật đủ8 rule, mỗi tham số có lý do định lượng, calib_deg0,5 giữ cố định; team/thresholds checkpoint PASS. Chưa có taglock-d27; không đọc/chạy sequence_05.

## 3. Ngưỡng và căn cứ

| Tham số | Giá trị | Căn cứ định lượng | Nguồn |
| --- | ---: | --- | --- |
| calib_deg | 0,5 | Cố định; fx=1000 px → 8,727 px | calib_log.json; thresholds.yaml |
| calib_min_frames | 3 | Cam03 seq01 vượt ngưỡng 12 frame, 8–19 | P1_threshold_runs.csv |
| size_cv | 0,05 | 41 track: P95=0,0208; track3 seq01 CV=0,1111, lệch tham chiếu 25% | track_health_01..04.csv; P1_threshold_statistics.csv |
| yaw_jump_deg | 120 | 40/41 track max=0°, 1/41 max=180° | track_health_01..04.csv |
| v_max_car_ms | 50 | 767 bước: P99=13,623 m/s; 2 bước 84,444/84,458 m/s | P1_threshold_statistics.csv |
| no_support_frames | 3 | 8/808 hộp-frame có 0 điểm, seq04 track90 frame4–11; 800 còn lại ≥336 | P1_support_points.csv |
| moving_px | 6 | 240 gap: P95=4,470 px; seq03 cam05 frame0–9 median gap=9,665 | P1_threshold_statistics.csv; P1_camera_segments.csv |
| support_drop_fraction | 0,20 | 680 baseline hợp lệ, 3 lần ≥20% tại seq02: 28,395%, 23,629%, 21,962%; ngoài seq02 max=17,053% | P1_support_drop_measurements.csv |
| max_acceleration_mps2 | 35 | 726 bộ ba: 722 giá trị ≤25,798; 4 đỉnh 837,856–849,754 m/s² | P1_acceleration_measurements.csv |

HealthCV=max(std(dim)/mean(dim)) toàn track; size_drift dùng lệch lớn nhất so median3 quan sát đầu >2×size_cv. Không coi hai phép đo như nhau. moving_speed_ms1,0; min_points10; match_gate_px120 và miền kích thước Car giữ hợp lý theo YAML.

Sáu rule nền mặc định/siết/nới:8/10/8 cờ;45 giá trị độ nhạy×4 sequence=180 trường hợp. Tám ruleB với cùng phương án:12/14/12; giữ0,20/35 của P2. Hai căn cứ P2 đã tái lập:3 giảm hỗ trợ trên20% ở seq02 và4 đỉnh gia tốc trên837 m/s² ở seq03. Không chọn ngưỡng bằng số cờ; chưa có điều chỉnh do sequence sạch đã xác nhận.

## 4. Cờ và quan sát thực tế

Flags chính thức P2 khớp chạy CLI bằng YAML mới: seq01/02/03/04=2/2/6/2. Tám registered rule thực sự được gọi32 lần. Seq01 có calib_step cam03 frame8–19=1,10° tương đương residual và size_drift track3 frame10–19=25%. Hai ruleB không thêm cờ seq01. Tất cả checked/correct vẫn trống.

Người dùng cho biết đã chỉnh cuboid track3 trên CVAT "để nó được đúng hơn". API xác nhận10 cuboid frame10–19 khác nhãn gốc sau chuẩn hóa góc±π: Lgốc5,440 m, Lhiện tại4,443 m tại frame10 và4,508 m tại frame19. Đây là xác nhận đã chỉnh sửa, chưa đủ finding để khẳng định cờ gốc đúng/sai hoặc kiểm trọn khoảng. Nhãn gốc vẫn giữ nguyên92 checksum, không khôi phục/ghi đè CVAT. Chưa có một cờ được ghi nhận đã kiểm bằng mắt với finding, phạm vi và ngân sách P3 hợp lệ. Mục này còn PARTIAL.

## 5. Thay đổi nhận định có căn cứ

Đã cập nhật nhận định số liệu: trước đây seq02 không có cờ từ6 rule nền; bật8 rule thì có2 cờ support drop tại track7 frame18–19 vàtrack9 frame19. Đây là thay đổi phạm vi checker, không phải trải nghiệm xem ảnh sai rồi sửa. Chưa có căn cứ để viết một trải nghiệm cá nhân đổi kết luận sau khi soi. Người dùng đã chỉnh track3, nhưng chưa cung cấp finding trước/sau đủ để gán nguyên nhân hay độ chính xác.

## 6. Phân biệt calibration và đồng bộ

| Seq/camera | Frame | Median theo frame đỗ/chạy px | Median gap px |
| --- | --- | --- | --- |
| 01/cam03 | 0–7 | 1.622/3.092 | 0.961 |
| 01/cam03 | 8–19 | 18.779/20.410 | 2.060 |
| 03/cam05 | 0–9 | 2.061/12.619 | 9.665 |
| 03/cam05 | 10–19 | 2.294/4.685 | 2.416 |

Đây là median của median từng frame; bảng gộp mọi đối tượng-frame được tách riêng trong P1_camera_residual_summary.csv, không trộn hai cách. Giá trị cũ1,623 px không tái lập đúng ở3 chữ số: đo lại1,622455→1,622 px. Seq01 cam03 cả đỗ/chạy tăng cùng từframe8, nghi calibration SNS. Seq03 cam05 frame0–9 xe đỗ2,061 px/chạy12,619 px, nghi đồng bộ SNS/PRC. Median(gap) không bằng hiệu hai median tổng hợp nói chung. Chưa xác nhận nguyên nhân bằng ảnh; ego-motion, ghép nhầm detection, occlusion và nhãn sai còn là khả năng.

## 7. Bằng chứng, QA và giới hạn

Chính thức: TEAM.md mụcT1; ket-qua/thresholds.yaml; bốn health và flags của P2; báo cáo này. Commit nguồn P223ea45a/4a49a42; threshold P144bda4e; PR#1 từThanhQuang sangmain, không tự merge.
Local: P1_final_analysis.json; P1_rule_invocations.csv; P1_branchB_comparison.csv; P1_support_drop_measurements.csv; P1_acceleration_measurements.csv; P1_camera_residual_summary.csv (12 nhóm), P1_camera_segments.csv (4 đoạn); P1_cvat_recheck.json; P1_review.html và P1_review_instructions.md.
Đã chuẩn bị nội dung cho P3 check_report và P5 slide1, chưa ghi đè file của họ. Chưa có present.pdf để soát. AI hỗ trợ code/số liệu/soạn văn bản; người dùng tự xem ảnh. Không ghi công cụ local thành điểm cộng khi chưa Lead giao.
Kiểm thử19 assertion hành vi8 rule và13 assertion reviewJS PASS; CLI khớp12 cờ chính thức;92 checksum gốc không đổi; pip check PASS. Test repo tests/test_labkit.py:82 FAIL do fixture thay Nguyen Van An trong TEAM đã chứa tên thật. Đề xuất bản sửa fixture độc lập cho Lead, không sửa checker/test chính thức để ép PASS.
Chưa đủ điều kiện checkpoint flags vì thiếu audit_log/check_report; holdout thiếu tag và kết quả P2; submit thiếu QC6/decision/PDF/hồ sơ nhóm hoàn chỉnh. Không tạo dữ liệu giả để vượt mốc. Không có precision/recall hoặc tuyên bố100% accuracy, không có điểm coach.

## 8. Exit ticket — bản giải thích để cá nhân đọc và xác nhận

Các câu dưới đây do AI hỗ trợ chuẩn bị; chưa được người dùng xác nhận đã hiểu. Không trình bày thành trải nghiệm xem ảnh của cá nhân.

1. **Xe đỗ khớp, xe chạy lệch10 px: lỗi gì?** Nghi đồng bộ thời gian camera–LiDAR/nhãn, mãSNS hoặcPRC: lệch thời gian làm vật chạy đi thêmv×Δt, xe đỗ ít chịu tác động. Không suy đượcΔt chỉ từ10 px khi thiếu độ sâu/tốc độ ảnh. So nhiều track, timestamp, ego-motion và nhóm đỗ/chạy để loại nhãn sai hoặc calibration.
2. **Vì sao khóa ngưỡng trước sequence05?** Giữ hold-out độc lập, tránh chỉnh theo bài kiểm tra. P2 phải hoàn tất T1–T3, qua checkpointflags, commit/taglock-d27 rồi chạy05 đúng1 lần bằng cấu hình đã khóa; không di chuyển tag, không tối ưu lại theo kết quả05.
3. **implied_speed80 m/s: hai nguyên nhân và một lượt xem?** Hai giả thuyết: IDswap sang xe khác hoặc tâm cuboid nhảy sai trên cùng xe (LBL). Kiểm timestamp/đơn vị/frame bằng số trước:0,1 s và80 m/s tương đương8 m. Sau P3 cho phép, xem frame đích ở camera nhìn rõ vùng cũ/mới và LiDAR: hộp ôm xe khác hay ở chỗ không có xe? Một ảnh có thể chưa đủ chứng minh danh tính; ảnh frame trước nếu chưa xem phải tính thêm lượt. Không hứa một lượt luôn đủ.

Nhớ ngắn: **chỉ xe chạy lệch → nghi thời gian; cả hai cùng lệch → nghi calibration. Khóa trước để kiểm công bằng. Tốc độ nhảy → kiểmID, tâm hộp vàdt.**

Còn cần: P3 đối chiếu ngân sách/ảnh đã mở khi sửa CVAT; người dùng cung cấp finding thực tế và xác nhận câu trả lời cá nhân; P3 ghi log, P2 chốt checked/correct, P4/P5 hoàn thiện phần nhóm. Chưa chuyển PARTIAL thành hoàn thành.
