Kiê# Báo cáo cá nhân — DangAnhTuyen-2A202603039

## 1. Thông tin thành viên

- Họ tên: Đặng Anh Tuyền
- MSSV: 2A202603039
- Email: 26ai.tuyenda@vinuni.edu.vn
- Bí danh & vai trò trong nhóm: P5 — Điều phối (giữ giờ, 5 slide, báo cáo nhóm, CVAT `sequence_04`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Tham gia rà soát và chốt cấu hình 8 luật Nhánh B trong `ket-qua/thresholds.yaml`, đặc biệt miền kích thước xe con `car_size_range.l: [3.0, 6.0]` m (40/41 track có `l_mean` trong `4.21–4.90 m`, riêng `track 5 seq04` dài `9.50 m`) và `min_points: 10`, `no_support_frames: 3` (8/808 hộp-frame có `0` điểm sau bỏ sàn ở `seq04 track 90`, 800/808 còn lại `>= 336` điểm).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_04 / frame 5 / track 5 / cam01` (`size_plausible`, `l=9.50 m`) — **cờ đúng (`LBL`)** vì cụm điểm LiDAR thân xe chỉ tập trung trong `[-2.85, +2.85] m`, hai đầu hộp rỗng và hình chiếu rộng `155.5 px` so với xe thật `107.7 px` (thừa `47.8 px`); đồng thời xác nhận `track 90` (`no_support`, frame 4–11) là **cờ đúng (`LBL`/`MDL`, ghost box)** vì không có xe thật trên ảnh `cam01` và không có detection 2D gần trong bán kính `158.9 px`.
- Một lần đổi ý khi thấy số liệu mới: Ban đầu nhìn `sequence_02` có 0 cờ từ 6 luật nền và độ lệch chiếu 3 camera chỉ `1.60–3.06 px` nên dự định Release toàn bộ `sequence_02`; sau khi `P2` chạy thêm luật Nhánh B `lidar_support_drop` (`28.4%` ở `track 7` và `22.0%` ở `track 9`) và xác nhận lỗi vị trí/bề rộng cuboid trên CVAT, nhóm chuyển sang **Rework** đúng 2 track này (`LBL`) và giữ **Release** các camera/track còn lại.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So sánh độ lệch hình chiếu (px) giữa nhóm xe đỗ và xe chạy — nếu cả xe đỗ lẫn xe chạy lệch gần như nhau theo bước nhảy từ một frame là lỗi calibration (`calib_step`, ví dụ `seq01/cam03` frame 8–19: xe đỗ `1.37 -> 18.71 px`, xe chạy `2.89 -> 20.53 px`; `seq05/cam01` frame 12–19: `2.31 -> 13.40 px` và `2.08 -> 12.41 px`); nếu xe đỗ khớp còn xe chạy lệch tăng theo vận tốc là lỗi đồng bộ thời gian (`moving_only`, ví dụ `seq03/cam05` frame 0–9: xe đỗ `1.93 px` vs xe chạy `12.48 px`).

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/` (`thresholds.yaml`, `audit_log.csv`, `flags_0N.csv`, `qc6.csv`, `decision.md`, `present.pdf`):
  - `TEAM.md` (thiết lập repo nhóm, phân công 5 thành viên và tiến độ T1–T6)
  - `report/team/group_report.md` (báo cáo tổng hợp nhóm)
  - `ket-qua/present.pdf` (5 slide trình bày)
  - Soi cờ CVAT cho `sequence_04` (ghi nhận qua `ket-qua/audit_log.csv` và `ket-qua/flags_04.csv`)

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng ở **đồng bộ thời gian (time synchronization)** giữa camera và LiDAR/nhãn, vì xe đỗ đứng yên nên vẫn khớp còn xe đang chạy đã di chuyển một quãng đường trong khoảng trễ thời gian nên hộp chiếu bị lệch khỏi thân xe. Mã nguyên nhân gốc: **`SNS`** (cảm biến/đồng bộ) hoặc **`PRC`** (quy trình xử lý đồng bộ dữ liệu).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để tránh rò rỉ dữ liệu kiểm tra (data leakage / overfitting vào tập hold-out). Khóa ngưỡng tại tag `lock-d27` đảm bảo `sequence_05` được đánh giá công bằng, khách quan đúng một lần với đúng bộ ngưỡng đã chọn từ dữ liệu thực hành `sequence_01..04`.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là **(1) ID swap** (một track ID nhảy sang gán cho một xe khác ở vị trí xa giữa hai frame liên tiếp) hoặc **(2) box nhảy vị trí / đặt sai mạnh (hoặc box ma / sai tâm cuboid)** của cùng một track. Một lượt mở ảnh CVAT tại đúng cặp frame xảy ra bước nhảy (kèm xem point cloud + ảnh camera tại vị trí cũ và mới của `track_id` đó) sẽ phân biệt được ngay: nếu track chuyển sang ôm một xe thật khác là **ID swap**, còn nếu không có xe thật ở vị trí nhảy tới (hoặc hộp văng khỏi thân xe gốc) là **lỗi đặt box / box ma**.
