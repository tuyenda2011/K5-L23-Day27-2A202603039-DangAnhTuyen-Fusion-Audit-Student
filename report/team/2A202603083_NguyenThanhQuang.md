# Báo cáo cá nhân — Nguyễn Thanh Quang — 2A202603083

**COMPLETED — công việc kiểm định cá nhân P1 đã hoàn thành theo xác nhận trực tiếp của người dùng ngày 14/12/2026 (GMT+7).** Hai cờ đúng; precision cá nhân **2/2 (100%)** trên hai cờ được xác nhận. Ngân sách **được cấp 6, đã dùng 6, còn lại 0 lượt**. Phần hồ sơ từng lượt và xác nhận ghi nhận chính thức của P3 đang chờ bổ sung; không đồng nghĩa toàn bộ hồ sơ nhóm đã hoàn tất.

## 1. Thông tin và xác nhận hiện hành

Nguyễn Thanh Quang; MSSV **2A202603083**; 26ai.quangnt@vinuni.edu.vn; P1 — Trưởng guideline, CVAT sequence_01. Nhóm DangAnhTuyen, lớp L23, nhánh B. T1/T2 và ba Exit ticket đã hoàn thành; chưa có điểm coach.

Xác nhận mới nhất của người dùng thay thế các trạng thái chưa xác nhận và số lượt chưa rõ ở các phiên trước. Không kiểm định lại, không mở thêm ảnh. Mã SNS/LBL và checked=yes, correct=yes là đề xuất bàn giao; P2/P3 chịu trách nhiệm cập nhật hồ sơ chính thức.

Đã đối chiếu hồ sơ P3 (`ket-qua/audit_log.csv`, `ket-qua/check_report.md`, báo cáo cá nhân P3), CSV finding và các bản ghi review, evidence, đối chiếu nhãn đã lưu trong local. Không tìm thấy mô tả trực quan chi tiết của hai cờ hoặc danh sách đầy đủ sáu lượt P1 trong các hồ sơ này. Bản ghi review JSON đã lưu không có issue. Chỉ ghi kết luận trực tiếp của người dùng và bằng chứng số đã xác minh; không suy mô tả hình ảnh từ residual, kích thước hoặc số điểm LiDAR.

## 2. Ngưỡng và căn cứ đã hoàn thành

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

## 3. Hai cờ đã được người dùng xác nhận đúng

| Cờ | Phạm vi sequence_01 | Kết luận người dùng | Đề xuất nguyên nhân | Đề xuất P2 |
| --- | --- | --- | --- | --- |
| calib_step | cam03, frame 8–19; track đại diện 4 và 7 | CỜ ĐÚNG | SNS | checked=yes, correct=yes |
| size_drift | track 3, frame 10–19; camera kiểm tra cam01 | CỜ ĐÚNG trên nhãn gốc | LBL | checked=yes, correct=yes |

### Calibration — cam03, frame 8–19

Residual tương đương **1,10° > 0,5°**. Ma trận calibration cam03 thay đổi khoảng **0,9° tại frame 8**; góc ma trận và góc residual là hai đại lượng khác nhau.

| Nhân chứng | Frame 7 (px) | Frame 8 (px) |
| --- | ---: | ---: |
| Track 4 — xe đỗ | 1,194 | 18,973 |
| Track 7 — xe chạy | 3,030 | 23,638 |

Median của median từng frame cho xe đỗ/chạy tăng từ **1,622/3,092 px** ở frame 0–7 lên **18,779/20,410 px** ở frame 8–19. Kết luận cờ đúng do người dùng xác nhận trực tiếp sau kiểm CVAT; đề xuất **SNS**. Chưa có mô tả chi tiết vị trí hộp/xe/điểm bằng mắt theo từng frame; không khẳng định đã xem mọi frame 8–19. Số liệu và metadata hỗ trợ bàn giao, không thay mô tả trực quan.

### Size drift — track 3, frame 10–19; kiểm trên cam01

| Frame / trạng thái nhãn | L (m) | W (m) | H (m) |
| --- | ---: | ---: | ---: |
| 9 — nhãn gốc | 4,351687 | 1,924454 | 1,537541 |
| 10 — nhãn gốc | 5,439609 | 1,924454 | 1,537541 |
| 10 — nhãn sau sửa đã lưu | 4,443421 | 2,015017 | 1,537541 |

Chiều dài cuboid **gốc tăng 25%**, size_cv gốc **0,1111**. Frame 10 sau sửa có L tăng 2,108% và W tăng 4,706% so kích thước tham chiếu; max drift 4,706% tại frame này thuộc chiều rộng. Health size_cv toàn track và rule drift so tham chiếu đầu track là hai phép đo khác nhau.

Kết luận **cờ gốc đúng** do người dùng xác nhận trực tiếp; đề xuất **LBL**. Nhãn sau sửa được ghi riêng để đối chiếu, không thay nhãn gốc hoặc chứng minh hình ảnh trước sửa. Hồ sơ đã lưu việc chỉnh 10 cuboid frame 10–19 để khớp hơn; chưa có mô tả trực quan cụ thể đầu/đuôi/thân xe trước và sau sửa. Số điểm hỗ trợ không tự chứng minh chất lượng fit. Không chỉnh thêm annotation hoặc chạy lại flags trên bản sửa.

## 4. Ngân sách và đối chiếu ghi nhận P3

| Ngân sách P1 | Số lượt | Nguồn |
| --- | ---: | --- |
| Được cấp | 6 | Người dùng xác nhận đã đối chiếu với Tá |
| Đã sử dụng | 6 | Xác nhận chính thức mới nhất của người dùng |
| Còn lại | 0 | 6 − 6 |

`audit_log.csv` hiện có 2 dòng P5 sequence_04 và **0 dòng P1**; `check_report.md` hiện ghi chính thức 2/2 cờ P5 đúng, còn hai cờ P1 ở 0/0. Vì vậy **precision cá nhân P1 theo người dùng là 2/2**, còn **P1 được P3 ghi nhận trong bảng hiện tại là 0/0 (chưa xác định)**. Không tự cập nhật thành precision nhóm 4/4 khi P3 chưa tích hợp; không suy tổng quỹ thực tế toàn nhóm từ hai dòng P5.

Danh sách đối chiếu số đã lưu gồm cam03 frame 7/8 × track 4/7 và cam01 frame 9/10 × track 3. Đây là sáu dòng bằng chứng theo frame/track, không phải danh sách sáu lượt mở ảnh thực tế. Không gán chúng thành lượt 1–6, không tự điền frame/track cho lượt còn thiếu. `P1_final_findings.csv` được tổng hợp thành **hai dòng cờ**, không dùng làm audit log. P3 cần đối chiếu sáu lượt thực tế từ lịch sử đã có, trừ trùng và kiểm giới hạn 30/nhóm, 10/sequence, 3/track; phân bổ từng lượt chưa có đủ hồ sơ để xác minh. T1 đã được ghi miễn quỹ trong TEAM.md. Không còn lượt dự phòng P1 và không mở thêm ảnh.

## 5. Bàn giao P2/P3 và hỗ trợ nhóm

**Tin bàn giao Tá (P3):** Tá ơi, Nguyễn Thanh Quang — P1, MSSV 2A202603083 đã hoàn thành kiểm định sequence_01. Người dùng xác nhận cả hai cờ đúng: calib_step cam03 frame 8–19, track đại diện 4/7, đề xuất SNS; size_drift track 3 frame 10–19 kiểm trên cam01, đề xuất LBL trên nhãn gốc. Residual tương đương 1,10° > 0,5°, bước ma trận khoảng 0,9° tại frame 8; track 4/7 frame 7→8 lần lượt 1,194→18,973 và 3,030→23,638 px. Median xe đỗ/chạy 1,622/3,092→18,779/20,410 px (median của median frame). Track 3 gốc L tăng 25%, frame 9→10: 4,351687→5,439609 m; sau sửa frame 10 L=4,443421 m; size_cv gốc=0,1111. Quỹ P1 được cấp 6, đã dùng 6, còn 0. Nhờ Tá ghi nhận hai cờ đúng, đối chiếu sáu lượt thực tế từ hồ sơ sẵn có rồi cập nhật audit_log.csv và precision trong check_report.md. Precision cá nhân theo xác nhận là 2/2; hồ sơ P3 hiện chưa có P1, không chép các dòng bằng chứng thành sáu lượt giả. Mô tả trực quan từng lượt chưa tìm thấy; không yêu cầu mở lại ảnh. Giữ riêng median gộp của P3 và median-theo-frame của P1.

**Tin bàn giao Đức (P2):** Đức ơi, P1 bàn giao hai cờ sequence_01 đã được người dùng xác nhận đúng: calib_step cam03 frame 8–19 (nhân chứng track 4/7), đề xuất SNS; size_drift track 3 frame 10–19 (kiểm cam01), đề xuất LBL. Nhờ Đức cập nhật checked=yes, correct=yes cho hai dòng flags_01.csv sau khi đối chiếu bàn giao. Calibration: residual 1,10° > 0,5°, ma trận đổi khoảng 0,9° tại frame 8; track 4/7 tăng 1,194→18,973 và 3,030→23,638 px. Size drift: nhãn gốc L+25%, frame 9 L=4,351687 m, frame 10 gốc L=5,439609 m; sau sửa L=4,443421 m, không thay bằng chứng gốc. P1 đã dùng 6/6 lượt, còn 0. Tiếp tục quy trình khóa ngưỡng: hoàn tất và kiểm T3, commit/tag/push lock-d27 trước khi chạy sequence_05 đúng một lần với ngưỡng đã khóa. P1 không sửa ngưỡng, tag hoặc chạy hold-out thay bạn.

**Bàn giao Lâm (P4):** Cập nhật QC6 và decision cho sequence_01 theo hai cờ đúng, đề xuất SNS cho calibration cam03 và LBL cho size drift track 3. Thay điều kiện còn chờ kiểm định P1 bằng kết quả đã xác nhận, ghi điều kiện xử lý/kiểm sau rework phù hợp; phân biệt nhãn gốc và bản sau sửa.

**Bàn giao Tuyền (P5):** Tích hợp kết quả P1, precision cá nhân 2/2, quỹ 6/6 còn 0 và nội dung slide 1 vào báo cáo nhóm, xuất bộ slide 5 trang. Ghi riêng việc P3 chưa tích hợp log/precision; không dùng ảnh dữ liệu trong báo cáo hoặc slide.

Nội dung bàn giao đã được ghi trong hồ sơ P1 để các thành viên tiếp nhận; chưa gửi qua kênh nhắn tin bên ngoài.

## 6. Đóng góp phân biệt calibration và đồng bộ đã lưu

| Seq/camera | Frame | N đỗ/chạy | Median gộp đỗ/chạy px — P3 | Median của median frame đỗ/chạy px — P1 | Median gap theo frame px |
| --- | --- | --- | --- | --- | ---: |
| 01/cam03 | 0–7 | 32/32 | 1,371/2,889 | 1,622/3,092 | 0,961 |
| 01/cam03 | 8–19 | 48/37 | 18,707/20,528 | 18,779/20,410 | 2,060 |
| 03/cam05 | 0–9 | 50/35 | 1,930/12,480 | 2,061/12,619 | 9,665 |
| 03/cam05 | 10–19 | 50/26 | 2,134/4,979 | 2,294/4,685 | 2,416 |

Median gap là median hiệu chạy−đỗ ghép theo frame, nói chung khác hiệu hai median tổng hợp. Cam03 seq01 cả hai nhóm tăng cùng biên, kèm bước ma trận; người dùng đã xác nhận cờ calibration đúng, đề xuất SNS. Cam05 seq03 nhóm đỗ khoảng 2 px, xe chạy cao hơn ở frame0–9: nghi đồng bộ SNS/PRC, chờ P4 kiểm. Không suy Δt chỉ từ px.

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

## 7. QA và điều kiện nộp nhóm

Đã fetch và pull `main` bằng fast-forward; nền trước lần chốt là `a46ab4856970bdb8b0bffe147e46f6049caeeedf`. Đã tích hợp tiếp hai commit P3 d3ba2d8 và 36cb3ff xuất hiện trong lúc chốt, giữ nguyên nội dung của P3; log vẫn chỉ có P5 và bảng P3 vẫn chưa ghi hai kết luận mới của P1. Các checkpoint chỉ kiểm hồ sơ, không chạy health/checker trên dữ liệu:

| Checkpoint | Kết quả | Nội dung còn thiếu |
| --- | --- | --- |
| team | PASS | Không có lỗi cấu trúc |
| thresholds | PASS | Không có lỗi cấu trúc |
| flags | PASS | Không có lỗi cấu trúc; hai cờ P1 vẫn chờ P2 ghi yes/yes |
| holdout | FAIL | Thiếu flags_holdout.csv |
| submit | FAIL | Thiếu flags_holdout.csv, present.pdf; group_report.md còn placeholder |

Flags PASS không xác nhận nội dung cờ hay đầy đủ sáu lượt P1. Chưa có tag `lock-d27` local/remote tại lần kiểm tra. Đã bảo toàn các tệp thành viên khác, ngưỡng và thay đổi RULES.md có sẵn; chỉ báo cáo cá nhân P1 được đưa vào commit. Bốn hồ sơ local cập nhật để bàn giao và tiếp tục bị Git bỏ qua. Không chạy lại T1/T2, mở ảnh, sửa annotation, chạy sequence_05, tạo/di chuyển tag hoặc thay log/flags/QC6/decision của thành viên khác.

Điều kiện nộp nhóm: P3 đối chiếu log sáu lượt và tích hợp precision; P2 hoàn thiện flags, khóa/push lock-d27 đúng quy trình trước hold-out một lần; P4 tích hợp QC6/decision; P5 hoàn thiện group_report.md và present.pdf 5 slide; checkpoint submit phải trả về 0. Kiểm tra fork public và tên repo theo SUBMISSION.md, đủ báo cáo/Exit ticket, từng thành viên tự nộp URL fork lên LMS theo hạn coach (GMT+7). Lần push P1 này chưa có nghĩa nhóm đủ điều kiện nộp.

## 8. Exit ticket

Ba Exit ticket **đã hoàn thành**; người dùng đã xác nhận ngày 14/12/2026: “Đã hiểu và có thể giải thích cả ba ý”. Nội dung có AI hỗ trợ chuẩn bị và đã được cá nhân kiểm lại.

1. **Xe đỗ khớp, xe chạy lệch 10 px:** nghi lệch thời gian camera–LiDAR/nhãn, SNS hoặc PRC; xe chạy đi thêm v×Δt trong khi xe đỗ ít chịu tác động. Cần timestamp, tốc độ và độ sâu để suy Δt; xét ego-motion, nhãn và ghép sai. Cả hai nhóm cùng lệch gợi calibration.
2. **Khóa ngưỡng trước sequence_05:** giữ hold-out độc lập, tránh chọn ngưỡng theo dữ liệu kiểm tra. P2 hoàn tất T1–T3, commit/tag/push lock-d27 trước khi chạy đúng một lần; không dịch tag hoặc tối ưu sau khi thấy kết quả.
3. **implied_speed báo 80 m/s:** hai khả năng là ID swap hoặc tâm hộp đặt sai (LBL). Kiểm dt/đơn vị trước; 0,1 s tương ứng bước nhảy 8 m. Về phương pháp, một lượt ở frame đích/camera rõ vùng cũ–mới, đối chiếu LiDAR và frame trước đã có để phân biệt hộp sang xe khác hay vị trí hộp sai; một ảnh có thể chưa đủ xác nhận danh tính. Đây là câu trả lời kiến thức, không thực hiện thêm lượt xem khi P1 đã hết quỹ.

## 9. Nội dung slide 1 bàn giao Tuyền

**Tiêu đề:** Chốt ngưỡng và kết quả kiểm định P1 — sequence_01.

- Căn cứ T2 đã hoàn thành: 41 track / 808 cuboid-frame; giữ sáu ngưỡng nền calib_deg=0,5°, size_cv=0,05, yaw_jump_deg=120°, v_max_car_ms=50, no_support_frames=3, moving_px=6. Hai tham số B/P2: support_drop_fraction=0,20; max_acceleration_mps2=35.
- Calibration: cam03, frame 8–19, track 4/7 — **cờ đúng theo người dùng**, đề xuất SNS; residual 1,10° > 0,5°, bước ma trận khoảng 0,9° tại frame 8; median xe đỗ/chạy 1,622/3,092→18,779/20,410 px.
- Size drift: track 3, frame 10–19, kiểm cam01 — **cờ gốc đúng theo người dùng**, đề xuất LBL; L gốc +25%, 4,351687→5,439609 m; frame 10 sau sửa L=4,443421 m; size_cv gốc=0,1111.
- P1 hoàn thành kiểm định; precision cá nhân **2/2**, ngân sách **6/6**, còn **0**. P3 đang chờ tích hợp sáu lượt thực tế và ghi nhận precision chính thức; không đồng nhất với bảng nhóm hiện mới ghi 2/2 của P5.

**Lời thuyết trình:** “P1 đã hoàn thành kiểm định sequence_01. Người dùng xác nhận calibration cam03 và size drift track 3 đều là cờ đúng; đề xuất nguyên nhân SNS và LBL. Góc residual 1,10 độ khác bước ma trận 0,9 độ. Chiều dài nhãn gốc tăng 25%; bản sau sửa được ghi riêng. Precision cá nhân là hai trên hai, đã dùng đủ sáu lượt và không còn ngân sách. Tá tiếp nhận hồ sơ để đối chiếu từng lượt và cập nhật bảng nhóm.”

Tuyền tích hợp nội dung vào slide 1 và bộ trình bày 5 trang; chưa có present.pdf để xác nhận đã soát bản xuất. Chỉ dùng bảng, biểu đồ hoặc sơ đồ; không đưa ảnh dữ liệu.
