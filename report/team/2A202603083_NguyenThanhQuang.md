# Báo cáo cá nhân — Nguyễn Thanh Quang — 2A202603083

Trạng thái **PARTIAL**, cập nhật 14/12/2026 (GMT+7). T1/T2 hoàn thành; ba Exit ticket đã được cá nhân xác nhận hiểu. Đã giải quyết khác biệt cách tổng hợp residual với P3 và bổ sung bằng chứng metadata calibration. Hai cờ sequence_01 còn thiếu finding trực quan và lịch sử quỹ ảnh được P3 đối chiếu. Chưa có điểm coach.

## 1. Thông tin thành viên

Nguyễn Thanh Quang; MSSV **2A202603083**; 26ai.quangnt@vinuni.edu.vn; P1 — Trưởng guideline, CVAT sequence_01. Nhóm DangAnhTuyen, lớp L23, nhánh bài **B**. Làm trực tiếp Git `main` theo chỉ đạo Lead.

## 2. Công việc thực tế và đóng góp

- **T1:** đã nạp sequence_01; Python3.11.9/.venv, CVAT2.85.0, task40/job44. Người dùng xác nhận frame0: track4 xe đỗ (median tốc độ0,360 m/s), track7 xe chạy (13,055 m/s), ba nhân chứng khớp trên cam01/03/05. Ghi nhận trong TEAM.md; T1 miễn quỹ, không thay xác nhận các frame sau. Hồ sơ nâng cấp CVAT/backup trước đó được giữ nguyên.
- **T2:** đối chiếu bốn health chính thức P2 với bản nháp: **41 track, 808 cuboid-frame**, giống từng dòng. Chốt sáu ngưỡng nền có lý do định lượng; kiểm tra hai tham số B do P2 triển khai. Health/rules nguồn P2 `23ea45a`, flags `4a49a42`, thresholds P1 `44bda4e`. Không nhận triển khai hai luật B hoặc chạy hold-out là công việc của mình.
- **T3:** đối chiếu số, annotation gốc/hiện tại; chuẩn bị sáu bản ghi cho P3/P2, bảng residual12 nhóm và nội dung slide1. Kiểm bằng mắt chưa có finding cụ thể được lưu.

Phiên này fetch/pull từ `1c076d4`: main đã mới nhất, không có commit remote mới của Đức/Tá/Lâm/Tuyền. Đã đọc bản P3 tại `efc68c5` qua merge `9d2f738`: hai finding P5 seq04, check_report và báo cáo P3. Giữ nguyên thay đổi RULES.md có sẵn ngoài commit; không sửa audit_log, checked/correct, QC hoặc báo cáo của thành viên khác.

## 3. Ngưỡng và căn cứ

| Tham số | Giá trị | Căn cứ practice01–04 |
| --- | ---: | --- |
| calib_deg | 0,5° | Tiêu chí cố định; fx=1000 px tương đương 8,727 px |
| size_cv | 0,05 | 41 track: health CV P95=0,0208; track3 seq01 CV=0,1111, drift gốc 25% |
| yaw_jump_deg | 120° | 40/41 track max=0°; 1/41 max=180° |
| v_max_car_ms | 50 m/s | 767 bước: P99=13,623 m/s; hai bước 84,444/84,458 m/s |
| no_support_frames | 3 | 8/808 hộp-frame có 0 điểm liên tiếp ở seq04 track90 frame4–11; 800 còn lại≥336 điểm |
| moving_px | 6 px | 240 gap: P95=4,470 px; seq03 cam05 frame0–9 median gap=9,665 px |
| support_drop_fraction — B/P2 | 0,20 | 680 baseline; ba bước giảm 28,395%/23,629%/21,962% ở seq02; ngoài seq02 max17,053% |
| max_acceleration_mps2 — B/P2 | 35 m/s² | 726 bộ ba: 722 giá trị≤25,798; bốn đỉnh 837,856–849,754 m/s² ở seq03 |

Tham số hỗ trợ giữ nguyên: calib_min_frames=3, moving_speed_ms=1, min_points=10, match_gate_px=120 và miền kích thước Car theo YAML. Health size_cv là max(std/mean) toàn track; rule size_drift dùng max lệch so median ba quan sát đầu **>2×size_cv=10%**. Hai phép đo khác nhau.

Thực nghiệm đã có: sáu rule nền mặc định/siết/nới=8/10/8 cờ; tám rule B=**12/14/12**. Độ nhạy lịch sử45 giá trị×bốn sequence; không chạy lại hoặc tối ưu thêm trong phiên này. Không suy độ đúng từ số cờ. Chưa có sequence được xác nhận sạch hoặc điều chỉnh vì sequence sạch; không nhận phần điểm đó. Ba bước support drop gộp thành hai cờ; bốn đỉnh gia tốc gộp thành hai cờ, không nhầm số mẫu với số cờ.

## 4. Cờ và quan sát thực tế

Flags P2 có 2/2/6/2 cờ theo seq01/02/03/04, tổng 12. Tám registered rule đã gọi 32 lần trong kiểm tra trước; yaw_flip là đầu ra của size_drift. Hai cặp implied_speed/abrupt_acceleration chồng trên cùng sự kiện không phải bốn lỗi gốc độc lập.

API đọc lại 14/12/2026 xác nhận **20 frame,10 track,200 cuboid,60 bộ calibration đúng nguồn**. Sau chuẩn hóa góc±π, chỉ10 cuboid track3 frame10–19 khác nhãn gốc. Job không có issue ghi finding (count=0). Annotation hiện tại và thời điểm cập nhật không xác định được ảnh đã mở. AI truy xuất0 ảnh, sửa 0 annotation trong phiên này; số0 này không phải quỹ người dùng đã dùng.

### Calibration — cam03, frame8–19

| Frame | Track4 — xe đỗ (px) | Track7 — xe chạy (px) |
| --- | ---: | ---: |
| 7 | 1,194 | 3,030 |
| 8 | 18,973 | 23,638 |

Residual tăng17,779/20,609 px ở cả xe đỗ/chạy. Median của median từng frame trước/sau là **1,622/3,092→18,779/20,410 px**. Cờ báo góc residual tương đương **1,102838°**, làm tròn1,10°, vượt0,5° trong12 frame.

Bằng chứng metadata bổ sung: ma trận cam_to_velo của **cam03 chỉ đổi tại frame8**, giữ nguyên sau đó; góc quay tương đối khoảng **0,900000°**, translation không đổi. Cam01/cam05 không đổi. Phép đo dùng inverse(R7)×R8 và ma trận quay trực chuẩn gần nhất (SVD) để tránh sai số ma trận nguồn đã làm tròn. Không nhầm góc ma trận0,9° với góc residual1,10°. Metadata CVAT đã đối chiếu với nguồn này.

**Kết luận số:** hỗ trợ mạnh giả thuyết thay đổi calibration cam03 từ frame8; đề xuất **SNS**. Timestamp nhãn cách đều 0,1 s không xác minh timestamp phơi sáng camera/LiDAR, nên chưa loại trừ sync đồng thời. Chưa có finding bằng mắt về hướng lệch/che khuất; chưa chốt cờ đúng/sai theo yêu cầu kiểm định. Hai frame biên không phải xác nhận trực quan toàn8–19.

### Size drift — track3, frame10–19; kiểm trên cam01

| Frame / nguồn | L (m) | W (m) | H (m) | Điểm hỗ trợ |
| --- | ---: | ---: | ---: | ---: |
| 9 — gốc=hiện tại | 4,351687 | 1,924454 | 1,537541 | 358 |
| 10 — gốc | 5,439609 | 1,924454 | 1,537541 | 352 |
| 10 — hiện tại sau sửa | 4,443421 | 2,015017 | 1,537541 | 352 |
| 19 — gốc | 5,439609 | 1,924454 | 1,537541 | 377 |
| 19 — hiện tại sau sửa | 4,508169 | 1,924454 | 1,500283 | 369 |

Nhãn gốc tăng riêng L **25%** từ frame10, W/H không đổi. Frame10 hiện tại L+2,108%, W+4,706%; max drift **4,706% là chiều rộng**. Max drift toàn track hiện tại 9,403% so25% gốc; max CV0,025931 so0,111111. Không chạy lại flags trên bản sửa.

Điểm hỗ trợ dùng points_in_box margin0,1 m sau bỏ sàn z>tâm_z−H/2+0,2 m, đúng checker. Frame10 cùng352 điểm ở hai hộp nên số điểm không tự phân biệt fit. Người dùng đã xác nhận chỉnh10 cuboid “để nó được đúng hơn”; chưa lưu finding cụ thể đầu/đuôi/thân xe trước/sau theo frame. Đề xuất **LBL**, mức hỗ trợ số mạnh cho thay đổi nhãn; chất lượng fit và cờ gốc vẫn chưa đủ bằng chứng trực quan.

Tách rõ nhãn gốc, annotation sau sửa, quan sát trước sửa và quan sát sau sửa. Không dùng sau sửa làm bằng chứng hình ảnh trước sửa. Nếu cần xem gốc, dùng lịch sử/bản chiếu chỉ đọc được Lead/P3 cho phép trên ảnh đã đối chiếu quỹ; chưa có phương pháp cụ thể được xác nhận. Không khôi phục task, ghi đè annotation hoặc chỉnh thêm cuboid.

### Ngân sách và finding còn thiếu

P3 cấp P1 **6 lượt**; đã dùng/còn lại **chưa xác định**. Nhật ký chính thức có hai lượt P5 seq04, mỗi track5/90 một lượt; chưa phải tổng sử dụng thực tế vì thiếu lịch sử P1. Không mặc định P1 dùng0, nhóm còn 28 hoặc10 cuboid sửa=10 lượt ảnh.

Bốn vị trí ưu tiên tạo sáu cặp frame/camera/track: cam03 frame7/8×track4/7 và cam01 frame9/10×track3. Nếu đều mới và tính theo track:2 lượt/track,6 lượt P1,6 lượt seq01; phải cộng lịch sử và trừ trùng trước khi chốt. Giới hạn P1/6, mỗi track/3, seq01/10, nhóm/30; T1 miễn quỹ. **Chưa xác nhận hai lượt dự phòng.**

local/P1_final_findings.csv giữ sáu dòng pending theo khung P5: seq/frame/track/cam/reviewer/reason/finding, kèm rule, kết luận, nguồn và mã nguyên nhân đề xuất. Finding số tách với finding trực quan thiếu; đây không phải sáu lượt đã xem. P3 là người duy nhất ghi audit_log, P2 chốt checked/correct sau finding thật. Precision P1 chưa xác định, không ghi0%.

Đã chuẩn bị một bảng duy nhất gồm bốn vị trí và lịch sử quỹ. Các phản hồi cho phép tiếp tục xử lý chưa chứa finding từng frame hoặc số lượt; không dùng thay xác nhận quan sát.

## 5. Thay đổi nhận định có căn cứ

Trước phiên này, chênh số đoạn P1/P3 còn ghi là cần thống nhất nguồn. Tái lập trực tiếp cho thấy **P3 dùng median gộp đối tượng-frame, P1 dùng median của median từng frame; cả hai đúng trong định nghĩa của mình**. Đổi nhận định từ “chưa rõ nguồn khác nhau” sang “khác cách tổng hợp, không có mâu thuẫn số”; không yêu cầu Tá thay số đúng bằng số P1.

Giả thuyết calibration trước đây chủ yếu dựa vào hai nhóm residual cùng tăng; nay có thêm bước ma trận cam03 tại frame8 khoảng 0,9°. Mức hỗ trợ số tăng, vẫn chưa phải xác nhận bằng mắt. Đây là thay đổi nhận định theo số/metadata, không dựng trải nghiệm đã xem ảnh. Kết luận cũ “seq02 không có cờ” chỉ đúng với sáu rule nền; bật hai rule B thì có hai cờ support drop.

## 6. Phân biệt calibration và đồng bộ — bàn giao P3

| Seq/camera | Frame | N đỗ/chạy | Median gộp đỗ/chạy px — P3 | Median của median frame đỗ/chạy px — P1 | Median gap theo frame px |
| --- | --- | --- | --- | --- | ---: |
| 01/cam03 | 0–7 | 32/32 | 1,371/2,889 | 1,622/3,092 | 0,961 |
| 01/cam03 | 8–19 | 48/37 | 18,707/20,528 | 18,779/20,410 | 2,060 |
| 03/cam05 | 0–9 | 50/35 | 1,930/12,480 | 2,061/12,619 | 9,665 |
| 03/cam05 | 10–19 | 50/26 | 2,134/4,979 | 2,294/4,685 | 2,416 |

Median gap là median hiệu chạy−đỗ ghép theo frame, nói chung khác hiệu hai median tổng hợp. Cam03 seq01 cả hai nhóm tăng cùng biên, kèm bước ma trận: nghi calibration SNS. Cam05 seq03 nhóm đỗ khoảng 2 px, xe chạy cao hơn ở frame0–9: nghi đồng bộ SNS/PRC, chờ P4 kiểm. Không suy Δt chỉ từ px.

| Sequence/camera | N đỗ/chạy | Median gộp đỗ/chạy px | Ghép/cơ hội | Độ phủ |
| --- | --- | --- | --- | ---: |
| 01/cam01 | 120/69 | 2,411/2,014 | 189/200 | 94,5% |
| 01/cam03 | 80/69 | 15,845/13,277 | 149/200 | 74,5% |
| 01/cam05 | 100/60 | 2,445/2,152 | 160/200 | 80,0% |
| 02/cam01 | 100/70 | 1,697/2,311 | 170/200 | 85,0% |
| 02/cam03 | 60/71 | 1,598/3,056 | 131/200 | 65,5% |
| 02/cam05 | 80/60 | 2,066/2,496 | 140/200 | 70,0% |
| 03/cam01 | 120/69 | 2,192/1,709 | 189/200 | 94,5% |
| 03/cam03 | 80/69 | 2,051/2,225 | 149/200 | 74,5% |
| 03/cam05 | 100/61 | 2,078/9,586 | 161/200 | 80,5% |
| 04/cam01 | 120/76 | 2,583/2,087 | 196/208 | 94,2% |
| 04/cam03 | 60/76 | 1,795/2,919 | 136/208 | 65,4% |
| 04/cam05 | 80/63 | 3,083/2,306 | 143/208 | 68,8% |

Tổng **1.913 cặp/2.424 cơ hội**; mỗi nhóm có cả xe đỗ/chạy tại 20/20 frame. Mẫu số gồm mọi cuboid-frame kể cả ngoài FOV, không phải tỷ lệ trên riêng vật nhìn thấy. N không phải lượt ảnh. Bảng12 nhóm P3 đã có median/N tương ứng ở độ chính xác hai chữ số; P1 bàn giao thêm cơ hội/độ phủ và định nghĩa hai cách tổng hợp.

Nearest-centre gate120 px không ghép một-một/theo ID; có thể ghép nhầm/bỏ lệch lớn. Ego-motion, che khuất, thành phần nhóm và nhãn sai còn ảnh hưởng. Góc residual không phải góc ma trận; số liệu không thay quan sát hoặc ground truth.

## 7. Bằng chứng, QA và giới hạn

Chính thức: TEAM.md; ket-qua/thresholds.yaml; bốn health/flags P2; audit_log/check_report P3; báo cáo này. Local hiện hành: P1_final_findings.csv, P1_handoff_to_P2_P3.md, P1_message_to_Ta_Duc.md, P1_check_report_contribution.md, P1_slide01_content.md. Bằng chứng số: P1_cvat_recheck.json, P1_t3_evidence.json, P1_track3_detailed_comparison.csv, P1_camera_residual_summary.csv, P1_residual_reconciliation.json, P1_history_recheck.json. Không push local/, dữ liệu, ảnh, PCD/BIN, ZIP, backup hoặc .env.

Kiểm tra trước PASS:19 assertion hành vi tám rule,13 assertion reviewJS,21 assertion ngân sách review, CLI khớp12 flags, pip check và 92 checksum nguồn. Kiểm tra review không xác nhận quỹ thật; hướng dẫn lịch sử “hai lượt dự phòng” đã bị thay thế. Phiên này không sửa thuật toán/test/checker hoặc làm lại T1/T2. Test repo đã biết FAIL ở tests/test_labkit.py:82 do fixture thay tên Nguyen Van An không có trong TEAM đã điền; không sửa để ép PASS.

Năm CLI checkpoint chạy lại để soát hồ sơ: **team/thresholds/flags PASS; holdout/submit FAIL**. Flags PASS chỉ chứng minh cấu trúc;12 dòng flags vẫn trống checked/correct. P3 đã có hai finding P5, còn 10 cờ chưa kiểm. Holdout thiếu flags_holdout.csv; submit còn thiếu QC6/decision/PDF, báo cáo P4 và group_report còn placeholder. Không tạo file giả hoặc gán điểm coach.

Chưa có tag lock-d27 local/remote tại lần đồng bộ này. Không đọc/chạy sequence_05, không tạo/di chuyển tag; P2 chịu trách nhiệm khóa/chạy hold-out đúng một lần. AI chỉ xử lý số/mã/văn bản trong phiên này, không đọc ảnh dữ liệu.

## 8. Exit ticket — đã được cá nhân xác nhận hiểu

Ngày 14/12/2026 người dùng xác nhận: “Đã hiểu và có thể giải thích cả ba ý”. Nội dung có AI hỗ trợ chuẩn bị; xác nhận hiểu không phải finding ảnh.

1. **Xe đỗ khớp, xe chạy lệch10 px:** nghi lệch thời gian camera–LiDAR/nhãn, SNS hoặc PRC; vật chạy đi thêm v×Δt còn xe đỗ ít chịu tác động. Cần timestamp, tốc độ ảnh/độ sâu để suy Δt; so nhiều track và loại ego-motion/nhãn/ghép sai. Cả hai nhóm cùng lệch gợi calibration.
2. **Khóa ngưỡng trước 05:** giữ hold-out độc lập, tránh chỉnh theo bài kiểm tra. P2 hoàn tất T1–T3, commit/tag/push lock-d27 rồi chạy05 đúng một lần với cấu hình đã khóa; không dịch tag hay tối ưu sau khi biết kết quả.
3. **implied_speed80 m/s:** có thể ID swap hoặc tâm hộp nhảy sai (LBL); kiểm dt/đơn vị trước,0,1 s tương ứng8 m. Sau P3 đối chiếu quỹ, xem frame đích ở camera rõ vùng cũ/mới và LiDAR để phân biệt hộp ôm xe khác hay khoảng trống. Một ảnh có thể chưa đủ chứng minh danh tính; ảnh frame trước mới mở tính thêm lượt.

## 9. Nội dung slide1 và bàn giao trực tiếp trên main

**Slide1 giao P5:** “Ngưỡng dựa trên 41 track/808 cuboid-frame; calib_deg giữ 0,5°; sáu ngưỡng nền và hai tham số B0,20/35. Tám rule cho 12 cờ (2/2/6/2); siết14, nới12, không suy độ đúng từ số cờ. Cam03 trước/sau 1,622/3,092→18,779/20,410 px, kèm bước ma trận0,9° tại frame8. Track3 nhãn gốc L+25%; bản đã sửa là nguồn khác. Hai cờ P1 chưa có finding trực quan/quỹ được đối chiếu.” Bảng ngưỡng ở mục 3; bố cục và lời thuyết trình ở local/P1_slide01_content.md. Chưa có present.pdf để kiểm slide thực tế; PDF chỉ dùng bảng/sơ đồ.

**Tin nhắn Tá — đã soạn, chưa gửi:** Đã tái lập số đoạn của bạn: median gộp1,371/2,889→18,707/20,528 px (N32/32→48/37), cùng đúng với median-theo-frame P1; không cần thay số. Nhờ ghi rõ cách tổng hợp và thêm độ phủ bảng 12 nhóm mục 6. P1 có sáu bản ghi pending; xin đối chiếu lịch sử frame/camera/track khi sửa track3, cách tính ảnh nhiều track/trừ trùng, tổng P1/6, seq01/10, từng track/3 và nhóm/30. Chưa có lượt dự phòng xác nhận. Giữ nguyên YAML;3 bước support drop/4 đỉnh gia tốc tương ứng2/2 cờ.

**Tin nhắn Đức — đã soạn, chưa gửi:** Seq01 cam03 frame8–19 residual1,10°>0,5°, ma trận đổi khoảng 0,9° tại frame8, đề xuất SNS; track3 frame10–19 nhãn gốc L+25%, đề xuất LBL. Hai cờ còn thiếu finding trực quan/quỹ, chưa điền yes/yes. P3 đã có hai finding P5 seq04 frame5/cam01 track5 và 90; nhờ đồng bộ flags_04 theo nguồn P3/P5. Sau đủ T3, Đức khóa/push lock-d27 và chạy05 một lần. Chưa xác định kênh nhắn nhóm; nội dung để người dùng gửi trực tiếp.

Phụ thuộc còn lại: người dùng cung cấp quan sát cụ thể; P3 xác minh quỹ/ghi log/precision; P2 cập nhật flags, khóa và hold-out; P4 làm QC6/decision/báo cáo cá nhân; P5 tích hợp slide1/PDF/group_report. Phần số và bàn giao P1 đã chuẩn bị; **chưa đủ căn cứ chuyển COMPLETED**. Không nhận công việc của người khác hoặc tuyên bố100/100 khi chưa được chấm.
