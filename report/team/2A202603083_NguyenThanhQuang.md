# Báo cáo cá nhân — NguyenThanhQuang-2A202603083

Trạng thái **PARTIAL**, cập nhật 14/12/2026 (GMT+7). T1/T2 đã hoàn thành, không làm lại. P3 đã cấp tổng 6 lượt cho P1 sequence_01; số đã dùng/còn lại chờ đối chiếu lịch sử mở ảnh và sửa track3. T3 P1 còn thiếu finding bằng mắt và đối chiếu quỹ; nhật ký P3 đã có hai lượt P5, chưa có lượt P1. Người dùng đã xác nhận hiểu cả ba ý Exit ticket. Chưa có điểm coach.

## 1. Thông tin thành viên

Nguyễn Thanh Quang; MSSV2A202603083; 26ai.quangnt@vinuni.edu.vn; P1 — Trưởng guideline, CVAT sequence_01; nhóm DangAnhTuyen, lớpL23, nhánh bài B, làm trực tiếp Git `main` theo chỉ đạo Lead.

## 2. Công việc thực tế và đóng góp

Đã chuẩn bị Python3.11.9/.venv, CVAT nâng từ2.74.1 lên2.85.0 theo hồ sơ phiên trước; backup7 volume và volume gốc được giữ nguyên. Task40/job44 có20 frame,10 trackID1–10 và200 cuboid keyframe. API kiểm lại60 bộ calibration của cam01/03/05 đúng nguồn, không có track trùng; không tạo lại task, không truy xuất ảnh hoặc sửa annotation bằng AI.

T1 đã được người dùng xác nhận: sequence_01 frame0, track4 xe đỗ median0,36 m/s, track7 xe chạy13,05 m/s; ba nhân chứng khớp ở cả ba camera. TEAM.md giữ nguyên ghi nhận T1. Đây không phải xác nhận cờ ở frame sau.

Health/rules P2 tại23ea45a và flags tại4a49a42 đã tích hợp trên main; giữ nguyên phần nhóm và thay đổi RULES.md local có sẵn. Bốn health chính thức giống bốn bản nháp từng dòng:41 track,808 cuboid-frame. Track3 seq01 size_cv0,1111; track2 seq03 yaw180°; track5 seq04 Lmean9,5 m; track90 có8 frame. Thresholds tại44bda4e bật đủ8 rule, mỗi tham số có lý do định lượng, calib_deg0,5 giữ cố định; team/thresholds checkpoint PASS. Chưa có taglock-d27; không đọc/chạy sequence_05.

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

Flags chính thức P2 khớp chạy CLI bằng YAML mới: seq01/02/03/04=2/2/6/2. Tám registered rule thực sự được gọi32 lần. Seq01 có calib_step cam03 frame8–19=1,10° tương đương residual và size_drift track3 frame10–19=25%. Hai ruleB không thêm cờ seq01. Tổng12 cờ thuộc9 loại đầu ra từ8 rule; tất cả checked/correct vẫn trống tại main9d2f738; nhật ký P3 đã xác nhận2 cờ seq04 từ P5, P2 chưa đồng bộ flags.

Người dùng cho biết đã chỉnh cuboid track3 trên CVAT "để nó được đúng hơn". API xác nhận10 cuboid frame10–19 khác nhãn gốc sau chuẩn hóa góc±π: Lgốc5,440 m, Lhiện tại4,443 m tại frame10 và4,508 m tại frame19. Đây là xác nhận đã chỉnh sửa, chưa đủ finding để khẳng định cờ gốc đúng/sai hoặc kiểm trọn khoảng. Nhãn gốc vẫn giữ nguyên92 checksum, không khôi phục/ghi đè CVAT. Riêng sequence_01 chưa có cờ được ghi nhận đã kiểm bằng mắt với finding, phạm vi và ngân sách P3 hợp lệ. Mục này còn PARTIAL.

Phân công do người dùng chuyển từ P3: calibration cam03 frame7–8, mỗi ảnh kiểm riêng track4 và track7; size drift cam01 track3 frame9–10. Bốn vị trí tương ứng sáu cặp frame/camera/track (track4:2, track7:2, track3:2). P3 phải chốt cách tính và trừ ảnh đã mở; nếu tính sáu lượt theo track thì chưa thể dành thêm hai lượt dự phòng. Đây là kế hoạch, chưa phải lượt đã dùng.

| Sequence | Frame | Track ID | Camera | Rule | Phát hiện thực tế | Kết luận cờ | Ảnh đã xem trước đó |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 7 | 4 | cam03 | calib_step, đối chứng trước bước nhảy | Chưa có finding người dùng xác nhận | Chưa đủ bằng chứng | Chưa đối chiếu P3 |
| sequence_01 | 7 | 7 | cam03 | calib_step, đối chứng trước bước nhảy | Chưa có finding người dùng xác nhận | Chưa đủ bằng chứng | Chưa đối chiếu P3 |
| sequence_01 | 8 | 4 | cam03 | calib_step | Chưa có finding người dùng xác nhận | Chưa đủ bằng chứng | Chưa đối chiếu P3 |
| sequence_01 | 8 | 7 | cam03 | calib_step | Chưa có finding người dùng xác nhận | Chưa đủ bằng chứng | Chưa đối chiếu P3 |
| sequence_01 | 9 | 3 | cam01 | size_drift, đối chứng trước bước nhảy | Chưa có finding người dùng xác nhận | Chưa đủ bằng chứng | Chưa đối chiếu P3 |
| sequence_01 | 10 | 3 | cam01 | size_drift | Chưa có finding; CVAT hiện tại là sau sửa | Chưa đủ bằng chứng về cờ gốc | Chưa đối chiếu P3 |

API đọc lại ngày14/12/2026: frame9 track3 gốc và hiện tại cùng L/W/H=4,351687/1,924454/1,537541 m; frame10 gốc=5,439609/1,924454/1,537541 m, hiện tại=4,443421/2,015017/1,537541 m. So median3 quan sát đầu: drift gốc frame9/10=0%/25%, hiện tại=0%/4,706%; ngưỡng rule giữ nguyên2×0,05=10%. Đây là so sánh số, không tự xác nhận chất lượng sau sửa hoặc cờ gốc đúng/sai.

Tách bốn lớp bằng chứng: (1) nhãn gốc giữ nguyên; (2) nhãn hiện tại từ API sau sửa; (3) quan sát trước sửa chưa có mô tả cụ thể frame/camera được người dùng xác nhận; (4) quan sát sau sửa frame9–10 chưa có finding được xác nhận trong phiên này. Không lấy ảnh hiện tại frame10 làm bằng chứng hình ảnh trước sửa. Nếu thiếu quan sát gốc, đề xuất P3/Lead cho phép người dùng so bản chiếu gốc chỉ đọc trên cùng ảnh đã tính quỹ, bằng công cụ tạm không lưu annotation, hoặc dùng lịch sử annotation trước sửa đã có. Chưa thực hiện đề xuất; không tạo task mới, không khôi phục/ghi đè cuboid. Khi chưa có phương pháp được phép và finding thật, giữ “chưa đủ bằng chứng”.

Ngân sách được cấp 6; đã dùng **chưa xác định**, còn **chưa xác định**. AI tải 0 ảnh và sửa 0 annotation trong phiên này; con số 0 này không phải số lượt người dùng đã dùng. Không suy 10 cuboid đã sửa thành 10 ảnh. Đề nghị P3 xác nhận nhóm/30, seq01/10, P1/6, track3/4/7 mỗi track/3 và danh sách ảnh cũ. Quỹ gắn track_id: cam03 kiểm hai track có thể cần hai bản ghi/lượt theo track. Chờ P3 chốt cách tính và danh sách trùng ảnh; không mặc định bốn vị trí là bốn lượt hoặc còn hai lượt dự phòng. Chưa nhận được xác nhận định lượng và danh sách ảnh cụ thể. T1 miễn quỹ theo TEAM, không mở lại.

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

Đối chiếu mới quanh biên cam03: riêng frame7 median đỗ/chạy=1,464/3,492 px; frame8=19,093/22,168 px. Residual riêng track4/7 lần lượt frame7=1,194/3,030 px và frame8=18,973/23,638 px. Góc residual tương đương đoạn8–19=1,102838° làm tròn1,10°, ngưỡng0,5° giữ nguyên. Số góc này không phải góc xoay calibration được ước lượng. Hướng dẫn người dùng so hộp chiếu với thân xe/điểm tại đúng cam03, ghi hướng lệch/che khuất cho từng track, không suy số px bằng mắt; hai frame không chứng minh đã xem toàn8–19.

## 7. Bằng chứng, QA và giới hạn

Chính thức: TEAM.md mụcT1; ket-qua/thresholds.yaml; bốn health và flags của P2; báo cáo này. Commit nguồn P223ea45a/4a49a42; threshold P144bda4e. PR#1/#2 đã đóng theo thông tin Lead; chỉ làm trực tiếp main.
Local: P1_final_analysis.json; P1_rule_invocations.csv; P1_branchB_comparison.csv; P1_support_drop_measurements.csv; P1_acceleration_measurements.csv; P1_camera_residual_summary.csv (12 nhóm), P1_camera_segments.csv (4 đoạn); P1_cvat_recheck.json; P1_review.html và P1_review_instructions.md.
Review v2 và P1_review_queue.csv giữ bốn vị trí ưu tiên; cách tính quỹ trong giao diện cũ chưa được P3 xác nhận nên không dùng giao diện đó để kết luận ngân sách. Giữ trạng thái review v1 để đối chiếu lịch sử. P1_final_findings.csv có sáu dòng **chờ xác nhận**, không phải nhật ký sáu lượt đã xem. P1_handoff_to_P2_P3.md có bảng đúng mẫu, số calibration, đối chiếu nhãn gốc/API hiện tại và tin nhắn hoàn chỉnh cho Tá/Đức; đã soạn, chưa gửi. P1_t3_evidence.json, P1_track3_original_vs_current.csv và P1_calibration_priority_evidence.csv giữ bằng chứng số local; không push local/ hoặc dữ liệu thô.
Đã chuẩn bị nội dung cho P3 check_report và P5 slide1, chưa ghi đè file của họ. Chưa có present.pdf để soát tại lần đồng bộ main này. AI hỗ trợ code/số liệu/soạn văn bản; người dùng tự xem ảnh. Không ghi công cụ local thành điểm cộng khi chưa Lead giao.
Kiểm thử19 assertion hành vi8 rule và13 assertion reviewJS PASS; CLI khớp12 cờ chính thức;92 checksum gốc không đổi; pip check PASS. Test repo tests/test_labkit.py:82 FAIL do fixture thay Nguyen Van An trong TEAM đã chứa tên thật. Đề xuất bản sửa fixture độc lập cho Lead, không sửa checker/test chính thức để ép PASS.
Checkpoint flags hiện PASS cấu trúc sau commit P3efc68c5; chưa đủ xác nhận nội dung để khóa vì10 cờ còn chờ và12 dòng flags chưa điền checked/correct. Holdout thiếu tag/kết quả P2; submit thiếu QC6/decision/PDF/hồ sơ nhóm hoàn chỉnh. Precision riêng P1 chưa xác định; nhóm tạm2/2 trên hai cờ P5 đã xem, không đại diện12 cờ. Không có recall, tuyên bố100% accuracy hoặc điểm coach.

Đồng bộ ngày14/12/2026: ban đầu origin/main8414dc2, sau đó nhận commit P3efc68c5 qua merge9d2f738 và pull --ff-only thành công. P3 thêm audit_log (2 lượt P5), check_report (precision2/2 trên2 cờ đã xem và12 nhóm residual), báo cáo cá nhân; hiện có4/5 báo cáo, thiếu P4. RULES.md local có thay đổi từ trước được bảo toàn ngoài commit. Phản hồi “ok xác nhận” cho phép tiếp tục nhưng không chứa finding từng frame hoặc số lượt; không dùng làm xác nhận đúng/sai.

## 8. Exit ticket — đã được cá nhân xác nhận hiểu

Các câu dưới đây do AI hỗ trợ chuẩn bị. Ngày14/12/2026, người dùng xác nhận: “Đã hiểu và có thể giải thích cả ba ý”. Đây là xác nhận hiểu nội dung, không phải xác nhận đã xem ảnh hoặc đã kiểm đúng hai cờ.

1. **Xe đỗ khớp, xe chạy lệch10 px: lỗi gì?** Nghi đồng bộ thời gian camera–LiDAR/nhãn, mãSNS hoặcPRC: lệch thời gian làm vật chạy đi thêmv×Δt, xe đỗ ít chịu tác động. Không suy đượcΔt chỉ từ10 px khi thiếu độ sâu/tốc độ ảnh. So nhiều track, timestamp, ego-motion và nhóm đỗ/chạy để loại nhãn sai hoặc calibration.
2. **Vì sao khóa ngưỡng trước sequence05?** Giữ hold-out độc lập, tránh chỉnh theo bài kiểm tra. P2 phải hoàn tất T1–T3, qua checkpointflags, commit/taglock-d27 rồi chạy05 đúng1 lần bằng cấu hình đã khóa; không di chuyển tag, không tối ưu lại theo kết quả05.
3. **implied_speed80 m/s: hai nguyên nhân và một lượt xem?** Hai giả thuyết: IDswap sang xe khác hoặc tâm cuboid nhảy sai trên cùng xe (LBL). Kiểm timestamp/đơn vị/frame bằng số trước:0,1 s và80 m/s tương đương8 m. Sau P3 cho phép, xem frame đích ở camera nhìn rõ vùng cũ/mới và LiDAR: hộp ôm xe khác hay ở chỗ không có xe? Một ảnh có thể chưa đủ chứng minh danh tính; ảnh frame trước nếu chưa xem phải tính thêm lượt. Không hứa một lượt luôn đủ.

Nhớ ngắn: **chỉ xe chạy lệch → nghi thời gian; cả hai cùng lệch → nghi calibration. Khóa trước để kiểm công bằng. Tốc độ nhảy → kiểmID, tâm hộp vàdt.**

Còn cần: P3 đối chiếu ngân sách/ảnh đã mở khi sửa CVAT; người dùng cung cấp finding thực tế; P3 ghi log, P2 chốt checked/correct, P4/P5 hoàn thiện phần nhóm. Người dùng đã xác nhận hiểu Exit ticket; chưa cung cấp quan sát cụ thể cho các ảnh ưu tiên. Chưa chuyển PARTIAL thành hoàn thành.

## 9. Nội dung slide1 bàn giao P5

P1 — Guideline và kiểm định sequence_01: giữ8 rule, calib_deg0,5°; T1/T2 đã xong. Hai ứng viên T3: cam03 frame8–19 residual tương đương1,10° và track3 frame10–19 drift gốc25%. Nhóm xe đỗ/chạy cam03 tăng1,622/3,092→18,779/20,410 px. Track3 đã sửa10 cuboid; phải tách bằng chứng gốc và sau sửa. P3 cấp6 lượt; bốn vị trí có thể là sáu lượt theo track, chưa xác định số đã dùng/còn lại hoặc lượt dự phòng. T3 PARTIAL, chưa có precision/accuracy được xác nhận. Slide chỉ dùng bảng/sơ đồ, không đưa ảnh dữ liệu; P5 tích hợp vào present.pdf khi có finding/log thật. Chưa có PDF để xác nhận đã soát slide hoàn chỉnh.

## 10. Bằng chứng bổ sung và bàn giao trực tiếp trên main

Đọc lại CVAT API ngày14/12/2026 (GMT+7), timestamp 2026-12-14T11:34:15.947551+07:00: version2.85.0; task40/job44;20 frame,10 track,200 cuboid;60 bộ calibration khớp nguồn;10 cuboid track3 đã sửa. Chỉ GET JSON sau xác thực, không lấy ảnh, không sửa annotation. Đối chiếu lại92 checksum nguồn PASS. Các phép đo bổ sung chỉ dùng sequence_01 và công thức hiện hành; không chạy lại toàn bộ T1/T2/thực nghiệm.

### 10.1. Biên calibration frame7–8

| Frame | Track | Median tốc độ toàn track (m/s) | Tốc độ bước trước → frame (m/s) | Residual cam03 (px) |
| --- | --- | ---: | ---: | ---: |
| 7 | 4 | 0.360 | 0.360 | 1.194 |
| 7 | 7 | 13.055 | 12.485 | 3.030 |
| 8 | 4 | 0.360 | 0.613 | 18.973 |
| 8 | 7 | 13.055 | 13.839 | 23.638 |

Tốc độ là khoảng cách tâm nhãn trong mặt phẳng XY chia Δt, không phải tốc độ đo bằng ảnh. Nhóm đỗ/chạy theo median toàn track ≤/>1 m/s. Frame7→8: residual track4 tăng **17,779 px**, track7 tăng **20,609 px**; median nhóm đỗ/chạy tăng **17,629/18,676 px**. Median đoạn trước/sau tăng **17,157/17,317 px**. Dấu hiệu cùng tăng hỗ trợ giả thuyết calibration hơn mô hình chỉ xe chạy lệch; còn cần loại trừ ghép detection sai, nhãn sai, che khuất và ego-motion. Chưa xác nhận SNS bằng mắt.

### 10.2. Track3 trước/sau sửa

| Frame | Nguồn | L/W/H (m) | L/W/H lệch tham chiếu (%) | Điểm hỗ trợ |
| --- | --- | --- | --- | ---: |
| 9 | Gốc | 4.351687/1.924454/1.537541 | +0.000/+0.000/+0.000 | 358 |
| 9 | API hiện tại | 4.351687/1.924454/1.537541 | +0.000/+0.000/+0.000 | 358 |
| 10 | Gốc | 5.439609/1.924454/1.537541 | +25.000/+0.000/+0.000 | 352 |
| 10 | API hiện tại | 4.443421/2.015017/1.537541 | +2.108/+4.706/+0.000 | 352 |
| 19 | Gốc | 5.439609/1.924454/1.537541 | +25.000/+0.000/+0.000 | 377 |
| 19 | API hiện tại | 4.508169/1.924454/1.500283 | +3.596/+0.000/-2.423 | 369 |

Tham chiếu là median ba quan sát đầu, L/W/H=4,351687/1,924454/1,537541 m cho cả hai nguồn. **4,706% tại frame10 là lệch chiều rộng và là max drift; riêng chiều dài lệch 2,108%.** Nhãn gốc tăng riêng chiều dài 25%, W/H không đổi từ frame10; đây là bước thay đổi cần kiểm nhãn, không phải bằng chứng trực quan hộp bị kéo dài.

Toàn 20 frame: CV L/W/H gốc=0,111111/0/≈0, hiện tại=0,011606/0,025931/0,007690; max CV giảm 0,111111→0,025931. Max drift so tham chiếu giảm 25%→9,403%, dưới điều kiện rule >10%; điều này không chứng minh annotation hiện tại đúng. Chiều dài hiện tại 4,351687–4,508169 m, rộng 1,924454–2,105402 m, cao 1,500283–1,574798 m. Không chạy lại checker trên bản sửa hoặc thay flags chính thức.

Điểm hỗ trợ tính bằng đúng `points_in_box` với margin 0,1 m sau bỏ sàn z > tâm_z − H/2 + 0,2 m. Bảng đủ 20 frame nằm local/P1_track3_detailed_comparison.csv. Frame10 cả gốc/hiện tại đều 352 điểm nên số điểm riêng lẻ không phân biệt chất lượng fit; frame19 gốc/hiện tại 377/369. Không dùng đếm điểm thay quan sát LiDAR. Bản gốc chỉ được xem đối chiếu bằng lịch sử có sẵn hoặc bản chiếu chỉ đọc khi Lead/P3 cho phép và đối chiếu quỹ; không tạo/khôi phục task.

### 10.3. Bảng residual 12 nhóm giao Tá

| Sequence/camera | n đỗ/chạy | Median gộp đỗ/chạy (px) | Chênh chạy−đỗ (px) | Ghép/cơ hội | Độ phủ |
| --- | --- | --- | ---: | --- | ---: |
| sequence_01/cam01 | 120/69 | 2.411/2.014 | -0.396 | 189/200 | 94.5% |
| sequence_01/cam03 | 80/69 | 15.845/13.277 | -2.568 | 149/200 | 74.5% |
| sequence_01/cam05 | 100/60 | 2.445/2.152 | -0.293 | 160/200 | 80.0% |
| sequence_02/cam01 | 100/70 | 1.697/2.311 | 0.614 | 170/200 | 85.0% |
| sequence_02/cam03 | 60/71 | 1.598/3.056 | 1.458 | 131/200 | 65.5% |
| sequence_02/cam05 | 80/60 | 2.066/2.496 | 0.430 | 140/200 | 70.0% |
| sequence_03/cam01 | 120/69 | 2.192/1.709 | -0.483 | 189/200 | 94.5% |
| sequence_03/cam03 | 80/69 | 2.051/2.225 | 0.175 | 149/200 | 74.5% |
| sequence_03/cam05 | 100/61 | 2.078/9.586 | 7.508 | 161/200 | 80.5% |
| sequence_04/cam01 | 120/76 | 2.583/2.087 | -0.496 | 196/208 | 94.2% |
| sequence_04/cam03 | 60/76 | 1.795/2.919 | 1.124 | 136/208 | 65.4% |
| sequence_04/cam05 | 80/63 | 3.083/2.306 | -0.777 | 143/208 | 68.8% |

Bảng dùng median gộp mọi đối tượng-frame, khác median của median theo frame ở mục 6. Tổng 1.913 cặp; mỗi nhóm đủ 20/20 frame có hai nhóm xe. Mẫu số gồm mọi cuboid-frame, kể cả ngoài FOV; không phải độ phủ riêng vật nhìn thấy. Góc residual tương đương không phải góc xoay calibration thật. Không có ground truth hoàn chỉnh; precision chỉ tính trên cờ có xác nhận thực tế. Hai dấu hiệu implied_speed/abrupt_acceleration cùng track không phải hai lỗi gốc độc lập. Bảng local/P1_camera_segments.csv giữ đối chiếu calibration seq01 và đồng bộ seq03. Check_report P3 tại9d2f738 đã có đủ12 nhóm với N và median gộp gần khớp bảng P1 ở mức làm tròn; chưa có cột cơ hội/độ phủ. Bảng đoạn P3 dùng số khác bảng median-theo-frame mục6 (ví dụ seq01 cam03 trước lỗi1,37/2,89px so với1,622/3,092px); cần P3 thống nhất cách tổng hợp và nguồn, không thay số hoặc trộn hai thống kê. Bàn giao giữ cả số và giới hạn của P1 để đối chiếu.

### 10.4. Tin nhắn bàn giao Tá và Đức — đã soạn, chưa gửi

Tá ơi: đã nhận audit_log/check_report/báo cáo P3 tại9d2f738, gồm2 finding P5 seq04 và đủ12 nhóm residual. P1 được cấp6 lượt nhưng đã dùng/còn lại chưa xác định; nhờ đối chiếu ảnh đã mở khi sửa track3, trừ trùng và chốt bốn vị trí/sáu cặp theo track. Sáu dòng P1 vẫn chờ finding, chưa ghi thành lượt thật. Nhờ bổ sung độ phủ ở mục10.3 và thống nhất cách tổng hợp bảng đoạn P3 với median-theo-frame P1 mục6; số khác không được trộn. Ngưỡng P1 giữ nguyên như YAML hiện hành, không chỉnh theo hold-out.

Đức ơi: check_report/audit_log đã có finding thật của P5 seq04 tại frame5/cam01 track5 (LBL) và90 (LBL/MDL); flags_04 còn trống checked/correct, nhờ cập nhật theo nguồn P3/P5. Seq01: calibration cam03 frame8–19 (1,10°>0,5°) nghi SNS; size drift gốc track3 frame10–19 dài+25% nghi LBL, cả hai vẫn thiếu finding P1. Frame10 sau sửa L+2,108%, W+4,706% không thay bằng chứng gốc. Checkpoint flags PASS cấu trúc nhưng chưa đủ xác nhận10 cờ còn lại. Sau đủ T3, Đức khóa/push lock-d27 rồi chạy05 đúng một lần.

Chưa xác định được kênh nhắn nhóm trong phiên này; xuất nội dung để người dùng gửi. local/P1_handoff_to_P2_P3.md chứa sáu bản ghi, nguồn gốc/sau sửa, bảng residual và kết quả checkpoint; local/ không push.

## 11. Kiểm tra nộp bài và phần chờ

Đã chạy lại đủ năm CLI sau khi pull9d2f738: `team`/`thresholds`/`flags` **PASS (exit0)**; `holdout`/`submit` **FAIL (exit1)**. Checkpoint flags chỉ xác minh cấu trúc, không chứng minh12 cờ đã được kiểm; P3 mới có2 cờ P5 xác nhận và10 cờ còn chờ. Checkpoint holdout chỉ kiểm tệp đầu ra, không chạy checker hoặc đọc sequence05. Không tạo/di chuyển tag. Chưa có remote lock-d27.

| Mục còn thiếu | Phụ trách | Ảnh hưởng / việc tiếp theo |
| --- | --- | --- |
| Finding cam03 frame7–8 track4/7; cam01 frame9–10 track3, tách trước/sau sửa | P1/người dùng; P3 đối chiếu | T3 P1 còn PARTIAL; chưa chốt đúng/sai, SNS/LBL hoặc precision |
| Lịch sử ảnh khi sửa track3, số đã dùng/còn lại P1/6, seq01/10, mỗi track/3 | P3 + P1 | Chưa xác minh hạn mức; không mặc định dùng 0/còn 6, không suy 10 cuboid=10 ảnh |
| Bổ sung lượt P1/P2/P4 vào audit_log và thống nhất bảng đoạn/độ phủ trong check_report | P3 Tá | Đã có2 lượt P5,12 nhóm residual; flags PASS cấu trúc,10 cờ còn chờ finding |
| checked/correct bốn flags, tag remote lock-d27 | P2 Đức | 12 dòng flags còn trống;2 cờ P5 đã có finding trong log,10 cờ còn chờ; chỉ khóa sau đủ T1–T3 |
| ket-qua/flags_holdout.csv | P2 Đức | Holdout FAIL; chỉ chạy một lần sau khóa, không đọc trước dữ liệu05 |
| ket-qua/qc6.csv, ket-qua/decision.md | P4 Lâm | Submit FAIL; mọi Hold/Rework cần điều kiện và đơn vị nhỏ nhất |
| ket-qua/present.pdf | P5 Tuyền/Lead | Submit FAIL; chưa có slide1 để rà PDF, nội dung P1 đã sẵn sàng |
| report/team/group_report.md | P5 Tuyền | Còn placeholder và câu nói đã khóa khi chưa có tag; phải cập nhật theo thực tế |
| Báo cáo 2A202603025_TranThoLam.md và hoàn thiện phần còn chờ trong các báo cáo | P4 và từng thành viên | Đã có4/5 báo cáo, P3 mới bổ sung tại9d2f738; P3 còn phần quan sát cá nhân/phản tư cần tự xác nhận |
| Báo cáo P5 có ba Exit ticket nhưng phần đóng góp/finding còn mục chờ | P5 Tuyền + P2 Đức | Hai finding seq04 đã có trong audit_log/check_report; flags_04 vẫn trống checked/correct, Đức cần cập nhật theo nguồn P3/P5 |
| Tên repo đúng mẫu SUBMISSION.md; nộp LMS từng người | Lead + cả nhóm | Repo hiện public nhưng tên khác mẫu K5-<Level>-DAY27-<TenNhom>-FusionAudit; Lead đối chiếu coach, không tự đổi URL; chưa có bằng chứng cả năm đã nộp LMS |

Slide1: P1_slide01_content.md đủ sáu ngưỡng, hai tham số B0,20/35,0, calib_deg0,5,41 track/808 cuboid-frame, so sánh12/14/12 và giới hạn. Chưa có PDF để xác nhận nội dung slide thực tế. Không ghi đè phần P3/P4/P5. Kết quả21 assertion review ngân sách đã PASS ở phiên trước; không phát triển thêm giao diện/thuật toán. Test gốc vẫn có lỗi fixture đã biết tại tests/test_labkit.py:82, không sửa test/checker để ép PASS.

P1 chưa hoàn thành100% vì finding thực tế và quỹ chưa đối chiếu; hồ sơ nhóm chưa đủ nộp. Ba Exit ticket đã xác nhận hiểu được giữ nguyên, không hỏi lại. Chưa có điểm coach; không khẳng định100/100.
