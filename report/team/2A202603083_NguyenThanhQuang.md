# Báo cáo cá nhân — Nguyễn Thanh Quang — 2A202603083

Trạng thái **PARTIAL — đã xác nhận thực hiện kiểm định và đối chiếu P3; còn thiếu bản ghi kết quả cụ thể và số lượt thực tế.** Cập nhật 14/12/2026 (GMT+7). T1/T2 và ba Exit ticket hoàn thành. Chưa có điểm coach.

## 1. Thông tin và xác nhận hiện hành

Nguyễn Thanh Quang; MSSV **2A202603083**; 26ai.quangnt@vinuni.edu.vn; P1 — Trưởng guideline, CVAT sequence_01. Nhóm DangAnhTuyen, lớp L23, nhánh bài B; làm trực tiếp Git main.

Ngày 14/12/2026 (GMT+7), người dùng xác nhận đã kiểm định trực quan trên CVAT và đối chiếu ngân sách với Tá (P3). Ghi nhận hai việc này đã thực hiện; không yêu cầu làm lại. Các nguồn truy xuất chưa chứa finding cụ thể, kết luận đúng/sai hoặc số lượt đã đối chiếu. Câu trả lời bổ sung nguyên văn là “3”, chưa xác định trường/hạn mức, nên không quy thành số lượt đã dùng.

## 2. Công việc và nguồn truy xuất

- T1 đã hoàn thành: CVAT2.85.0, task40/job44; track4 xe đỗ, track7 xe chạy; ba nguồn khớp frame0 trên cam01/03/05, ghi trong TEAM.md. Không làm lại.
- T2 đã hoàn thành: 41 track, 808 cuboid-frame; sáu ngưỡng nền và căn cứ định lượng; không chạy lại hay tối ưu thêm. Hai luật B thuộc P2.
- Đã pull main từ 82e9648 đến **90745b6**, giữ nguyên công việc thành viên và thay đổi RULES.md có sẵn ngoài commit. Đức đã cập nhật 2 cờ P5 yes/yes; Lâm đã nộp QC6, decision và báo cáo cá nhân. Còn 10 cờ ở seq01–03 chưa có checked/correct trong CSV.
- Đã đọc lại 6 phiên lưu trữ ngày 14/12/2026, CSV finding, hồ sơ local và review JS v1/v2. Không có bản xuất review mới trong Downloads; không có trình duyệt/tab kết nối để đọc trạng thái review. API CVAT task40/job44 hiện có 0 issue; PR #1 có 0 bình luận. Các nguồn này chưa cung cấp finding theo frame hoặc số lượt. Giới hạn truy xuất này không chứng minh người dùng chưa kiểm.
- Lần chốt này chỉ truy xuất JSON review, lịch sử và văn bản; không tải ảnh, sửa annotation, chạy05, sửa thresholds, audit_log, flags hoặc tag.

## 3. Ngưỡng và căn cứ đã hoàn thành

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

## 4. Hai cờ P1 — nguồn gốc và kết quả bàn giao

Flags sequence_01 có một cờ camera calib_step (track_id trống trong flags, nhân chứng track4/7) và một cờ size_drift track3. Sáu bản ghi frame/track trong local là bản ghi đối chiếu, không phải sáu cờ hoặc sáu lượt ảnh đã dùng. Kết luận đúng/sai và checked/correct đề xuất chưa được điền khi thiếu kết quả cụ thể.

### Calibration — cam03, frame8–19

| Frame | Track4 — xe đỗ (px) | Track7 — xe chạy (px) |
| --- | ---: | ---: |
| 7 | 1,194 | 3,030 |
| 8 | 18,973 | 23,638 |

Residual tăng17,779/20,609 px ở cả xe đỗ/chạy. Median của median từng frame trước/sau là **1,622/3,092→18,779/20,410 px**. Cờ báo góc residual tương đương **1,102838°**, làm tròn1,10°, vượt0,5° trong12 frame.

Bằng chứng metadata bổ sung: ma trận cam_to_velo của **cam03 chỉ đổi tại frame8**, giữ nguyên sau đó; góc quay tương đối khoảng **0,900000°**, translation không đổi. Cam01/cam05 không đổi. Phép đo dùng inverse(R7)×R8 và ma trận quay trực chuẩn gần nhất (SVD) để tránh sai số ma trận nguồn đã làm tròn. Không nhầm góc ma trận0,9° với góc residual1,10°. Metadata CVAT đã đối chiếu với nguồn này.

**Kết luận số:** hỗ trợ mạnh giả thuyết thay đổi calibration cam03 từ frame8; đề xuất **SNS**. Timestamp nhãn cách đều 0,1 s không xác minh timestamp phơi sáng camera/LiDAR, nên chưa loại trừ sync đồng thời. Người dùng xác nhận đã kiểm; finding bằng mắt và kết luận đúng/sai cụ thể chưa được lưu để bàn giao. Hai frame biên không phải xác nhận trực quan toàn8–19.

### Size drift — track3, frame10–19; kiểm trên cam01

| Frame / nguồn | L (m) | W (m) | H (m) | Điểm hỗ trợ |
| --- | ---: | ---: | ---: | ---: |
| 9 — gốc=hiện tại | 4,351687 | 1,924454 | 1,537541 | 358 |
| 10 — gốc | 5,439609 | 1,924454 | 1,537541 | 352 |
| 10 — hiện tại sau sửa | 4,443421 | 2,015017 | 1,537541 | 352 |
| 19 — gốc | 5,439609 | 1,924454 | 1,537541 | 377 |
| 19 — hiện tại sau sửa | 4,508169 | 1,924454 | 1,500283 | 369 |

Nhãn gốc tăng riêng L **25%** từ frame10, W/H không đổi. Frame10 hiện tại L+2,108%, W+4,706%; max drift **4,706% là chiều rộng**. Max drift toàn track hiện tại 9,403% so25% gốc; max CV0,025931 so0,111111. Không chạy lại flags trên bản sửa.

Điểm hỗ trợ dùng points_in_box margin0,1 m sau bỏ sàn z>tâm_z−H/2+0,2 m, đúng checker. Frame10 cùng352 điểm ở hai hộp nên số điểm không tự phân biệt fit. Người dùng đã xác nhận chỉnh10 cuboid “để nó được đúng hơn”; chưa lưu finding cụ thể đầu/đuôi/thân xe trước/sau theo frame. Đề xuất **LBL**, mức hỗ trợ số mạnh cho thay đổi nhãn; finding về chất lượng fit và kết luận cờ gốc chưa được ghi lại trong hồ sơ.

Tách rõ nhãn gốc, annotation sau sửa, quan sát trước sửa và quan sát sau sửa. Không dùng sau sửa làm bằng chứng hình ảnh trước sửa. Lần chốt này chỉ ghi lại kết quả đã quan sát; không yêu cầu soi lại ảnh, không khôi phục task hoặc chỉnh thêm cuboid.



### Ngân sách đã được người dùng xác nhận đối chiếu

P3 cấp P1 **6 lượt**. Người dùng xác nhận đã đối chiếu với P3; số chi tiết chưa được lưu trong nguồn truy xuất.

| Hạn mức | Đã dùng | Còn lại | Giới hạn |
| --- | --- | --- | ---: |
| P1 | Chưa xác định | Chưa xác định | 6 |
| sequence_01 | Chưa xác định | Chưa xác định | 10 |
| Track3 / track4 / track7, mỗi track | Chưa xác định | Chưa xác định | 3 |
| Toàn nhóm | Chưa xác định | Chưa xác định | 30 |

audit_log.csv có 2 dòng P5 sequence_04; không đủ để suy tổng thực tế toàn nhóm hoặc nhóm còn 28. Bốn vị trí ưu tiên tương ứng sáu bản ghi track: cam03 frame7/8 × track4/7, cam01 frame9/10 × track3. Đây là danh sách bàn giao, không phải số lượt ảnh thực dùng. Không suy “3” là P1 dùng 3/còn 3, không suy 10 cuboid sửa là 10 lượt. Chưa lưu danh sách ảnh cũ và quy tắc đếm/trừ trùng từ P3. T1 miễn quỹ; không mặc định còn hai lượt dự phòng.

## 5. Bàn giao đã soạn cho Tá và Đức

**Tin gửi Tá (P3), từ Nguyễn Thanh Quang — reviewer P1:** Người dùng xác nhận đã kiểm CVAT và đối chiếu quỹ với bạn. Bàn giao sequence_01: (1) cam03, frame8–19, track4 xe đỗ và track7 xe chạy, rule calib_step; reason: residual 1,10° vượt 0,5°, ma trận đổi khoảng 0,9° tại frame8; finding số tại frame7→8: track4 1,194→18,973 px, track7 3,030→23,638 px. (2) cam01, track3, frame10–19, rule size_drift; reason: nhãn gốc L tăng 25%, frame9→10 là 4,351687→5,439609 m; bản sau sửa frame10 L=4,443421 m, W=2,015017 m. Finding trực quan trước/sau và kết luận đúng/sai chưa có trong hồ sơ; mã nguyên nhân đề xuất lần lượt SNS/LBL, chưa chốt thay kết quả thực tế. P1 được cấp 6 lượt; các số đã dùng/còn lại và quy tắc trừ trùng chưa được ghi lại. P3 ghi audit_log và precision từ kết quả thực tế đã đối chiếu; không yêu cầu kiểm lại ảnh. Median gộp của P3 và median-theo-frame của P1 đều đúng theo định nghĩa, không cần thay số P3.

**Tin gửi Đức (P2), từ Nguyễn Thanh Quang — reviewer P1:** Sequence_01 có hai cờ: calib_step, cam03 frame8–19, nhân chứng track4/7, reason residual 1,10°>0,5° cùng bước ma trận 0,9° tại frame8; finding số track4/7 ở frame7→8 lần lượt 1,194→18,973 và 3,030→23,638 px, đề xuất SNS. Size_drift, track3 frame10–19, kiểm trên cam01, reason nhãn gốc L+25%; finding gốc frame9→10 L=4,351687→5,439609 m; bản sau sửa frame10 L=4,443421 m, max drift frame10 4,706% do W, đề xuất LBL. Người dùng xác nhận đã kiểm, nhưng finding trực quan và kết luận đúng/sai cụ thể chưa được ghi lại, nên checked/correct đề xuất còn trống. Không dùng nhãn sau sửa để thay kết luận trên nhãn gốc. Hai cờ P5 sequence_04 đã được Đức đồng bộ yes/yes ở 7298d53. Khi đủ T3, Đức khóa/push lock-d27 rồi chạy sequence_05 đúng một lần.

Đây là nội dung đã soạn; chưa gửi qua kênh nhắn tin.

## 6. Phân biệt calibration và đồng bộ — đóng góp P3 đã hoàn thành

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

## 7. QA, checkpoint và giới hạn

Chạy checkpoint trên hồ sơ main hiện hành: **team/thresholds/flags PASS**; **holdout/submit FAIL**. Đây là kiểm tra hồ sơ, không chạy lại T1/T2 hoặc thuật toán trên dữ liệu. Flags PASS chỉ xác nhận cấu trúc, không xác nhận đúng/sai. Holdout thiếu flags_holdout.csv; submit còn thiếu flags_holdout.csv, present.pdf và group_report còn placeholder. QC6, decision và báo cáo P4 đã có, không còn là hồ sơ thiếu. Không tạo tệp giả để qua checkpoint.

Các kiểm tra hành vi rule đã hoàn thành ở phiên trước: 19 assertion tám rule, 13 assertion reviewJS, 21 assertion ngân sách review. Không chạy lại vì chỉ sửa văn bản; test repo đã biết lỗi fixture tại tests/test_labkit.py:82, không sửa test/checker để ép PASS. Soát UTF-8, diff, quyền sở hữu và danh sách tệp commit trước push; chỉ đưa báo cáo P1 vào commit, không đưa local/, ảnh, dữ liệu, ZIP, backup, credentials hoặc .env.

Nguồn chính thức: TEAM.md; ket-qua/thresholds.yaml; health/flags P2; audit_log/check_report P3. Nguồn local: P1_final_findings.csv, P1_handoff_to_P2_P3.md, P1_message_to_Ta_Duc.md, P1_slide01_content.md, P1_completion_checkpoints.json, P1_closeout_review_records.json. Tại lần kiểm tra, chưa có lock-d27 local/remote. P1 không tạo hoặc dịch tag; P2 phụ trách holdout.

## 8. Exit ticket — đã được cá nhân xác nhận hiểu

Ngày 14/12/2026 người dùng xác nhận: “Đã hiểu và có thể giải thích cả ba ý”. Nội dung có AI hỗ trợ chuẩn bị; xác nhận hiểu không phải finding ảnh.

1. **Xe đỗ khớp, xe chạy lệch10 px:** nghi lệch thời gian camera–LiDAR/nhãn, SNS hoặc PRC; vật chạy đi thêm v×Δt còn xe đỗ ít chịu tác động. Cần timestamp, tốc độ ảnh/độ sâu để suy Δt; so nhiều track và loại ego-motion/nhãn/ghép sai. Cả hai nhóm cùng lệch gợi calibration.
2. **Khóa ngưỡng trước 05:** giữ hold-out độc lập, tránh chỉnh theo bài kiểm tra. P2 hoàn tất T1–T3, commit/tag/push lock-d27 rồi chạy05 đúng một lần với cấu hình đã khóa; không dịch tag hay tối ưu sau khi biết kết quả.
3. **implied_speed80 m/s:** có thể ID swap hoặc tâm hộp nhảy sai (LBL); kiểm dt/đơn vị trước,0,1 s tương ứng8 m. Sau P3 đối chiếu quỹ, xem frame đích ở camera rõ vùng cũ/mới và LiDAR để phân biệt hộp ôm xe khác hay khoảng trống. Một ảnh có thể chưa đủ chứng minh danh tính; ảnh frame trước mới mở tính thêm lượt.

## 9. Slide1 bàn giao Tuyền và phụ thuộc còn lại

**Tiêu đề:** Chốt ngưỡng từ 41 track / 808 cuboid-frame.

- Sáu ngưỡng nền: calib_deg=0,5°; size_cv=0,05; yaw_jump_deg=120°; v_max_car_ms=50; no_support_frames=3; moving_px=6. Căn cứ ở bảng ngưỡng báo cáo P1.
- Hai tham số B do P2 triển khai: support_drop_fraction=0,20; max_acceleration_mps2=35. Tám rule cho 12 cờ (2/2/6/2); siết 14, nới 12 là thực nghiệm đã lưu, không phải precision.
- Sequence_01: residual tương đương 1,10° và bước ma trận 0,9° tại frame8 là hai đại lượng khác nhau. Track3 gốc L+25%; nhãn sau sửa ghi nguồn riêng.
- Người dùng xác nhận đã kiểm và đối chiếu quỹ; finding/kết luận chi tiết và số lượt chưa được ghi lại, chưa công bố precision P1. Nhóm hiện có 2/2 cờ P5 đúng đã ghi log.

**Lời thuyết trình:** “Chúng tôi chọn sáu ngưỡng từ phân bố 41 track, giữ calibration 0,5 độ. Hai tham số B là giảm hỗ trợ 20% và gia tốc 35 m/s². Tám luật tạo 12 cờ; số cờ không đo độ đúng. Ở sequence_01 cần tách góc residual 1,10 độ với bước ma trận 0,9 độ, và tách nhãn track3 gốc tăng dài 25% với bản đã sửa. Kết quả quan sát và quỹ đã được người dùng xác nhận thực hiện, còn thiếu bản ghi chi tiết để chốt P1.”

Nội dung slide1 đã soạn để Tuyền tích hợp; chưa có present.pdf để soát bản trình bày. Chỉ dùng bảng/sơ đồ, không ảnh dữ liệu.

- P1: bổ sung bản ghi kết quả đã quan sát của hai cờ và số lượt đã đối chiếu; không làm lại kiểm định. Chưa đủ hồ sơ chuyển COMPLETED.
- P3 (Tá): ghi finding P1, quỹ và precision vào hồ sơ chính thức; giữ định nghĩa median, tích hợp độ phủ 1.913/2.424 nếu dùng bảng P1.
- P2 (Đức): nhận kết luận P1 và các reviewer còn lại, cập nhật flags; khóa/push lock-d27 sau đủ T3; chạy holdout một lần. Hai cờ P5 đã đồng bộ.
- P4 (Lâm): đã có qc6.csv, decision.md và báo cáo cá nhân từ d43b47a/90745b6; cập nhật quyết định sau khi nhận finding P1 và các kết quả còn chờ. Điều kiện mở ảnh cũ ở seq01 cần thay bằng kết quả đã thực hiện khi có bản ghi; không yêu cầu P1 soi lại.
- P5 (Tuyền): tích hợp slide1, xuất present.pdf, hoàn thiện group_report.md.
