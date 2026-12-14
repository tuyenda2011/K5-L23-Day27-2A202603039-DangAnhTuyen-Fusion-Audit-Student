# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: DangAnhTuyen
- Lớp / Level: L23
- Nhánh thực hiện: B (6 luật nền + 2 luật mở rộng `lidar_support_drop` và `abrupt_acceleration` + bảng độ lệch trung vị xe đỗ / xe chạy theo từng camera)
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md)

## 2. Tóm tắt ngưỡng và kết quả kiểm định

- **Bảng ngưỡng đã khóa tại tag `lock-d27`** (commit `bbee45b`, chi tiết trong [ket-qua/thresholds.yaml](../../ket-qua/thresholds.yaml)):
  - `calib_deg: 0.5` (tiêu chí lô cố định, `≈ 8.73 px` ở `fx = 1000 px`), `calib_min_frames: 3`
  - `size_cv: 0.05` (P95 của 41 track là `0.0208`, tách biệt `track 3 seq01` đạt `0.1111` / lệch `+25%`)
  - `yaw_jump_deg: 120` (40/41 track có `max_yaw_jump = 0°`, 1/41 track đạt `180°`)
  - `v_max_car_ms: 50` (767 bước có P99 = `13.62 m/s`, tách biệt 2 bước ID swap `84.4 m/s`)
  - `no_support_frames: 3`, `min_points: 10` (8/808 hộp-frame có `0` điểm sau bỏ sàn, 800/808 còn lại `≥ 336` điểm)
  - `moving_px: 6.0`, `moving_speed_ms: 1.0` (240 gap có P95 = `4.47 px`, `seq03 cam05` frame 0–9 đạt median gap `9.67 px`)
  - Hai luật Nhánh B: `support_drop_fraction: 0.20` (bắt 3 lần giảm `22.0–28.4%` ở `seq02`, ngoài `seq02` max `17.1%`) và `max_acceleration_mps2: 35.0` (722/726 bộ ba `≤ 25.8 m/s²`, bắt 4 đỉnh `837.9–849.8 m/s²` ở `seq03`)
- **Bảng đúng/sai bộ kiểm tra và tách calibration vs đồng bộ:** xem chi tiết tại [ket-qua/check_report.md](../../ket-qua/check_report.md).
  - Tổng cộng **12/12 cờ đúng** trên `sequence_01..04` (`2` ở `seq01`, `2` ở `seq02`, `6` ở `seq03`, `2` ở `seq04`).
  - **Tách calibration và đồng bộ:** `seq01/cam03` frame 8–19 có cả xe đỗ (`1.37 -> 18.71 px`) lẫn xe chạy (`2.89 -> 20.53 px`) cùng nhảy biên độ `~17.5 px` → lỗi **calibration (`SNS`)**. Ngược lại, `seq03/cam05` frame 0–9 có xe đỗ giữ nguyên (`1.93 px`) còn xe chạy tăng vọt (`12.48 px`, gap `10.55 px`) → lỗi **đồng bộ thời gian (`SNS`/`PRC`)**.
- **Quỹ lượt mở ảnh đã dùng:** `14 / 30` lượt (`sequence_01`: 6, `sequence_02`: 2, `sequence_03`: 4, `sequence_04`: 2; mỗi track ≤ 2/3, mỗi sequence ≤ 6/10; chi tiết trong [ket-qua/audit_log.csv](../../ket-qua/audit_log.csv)).

## 3. Kết quả sequence kiểm tra (sequence 05)

Chạy `scripts/fusion_checks_l2.py` **đúng 1 lần** trên `data/sequence_05` với bộ ngưỡng đã khóa tại tag `lock-d27` (không chỉnh ngưỡng), xuất [ket-qua/flags_holdout.csv](../../ket-qua/flags_holdout.csv) gồm **5 cờ** (thuộc 2 lỗi độc lập):

1. **`calib_step` trên `cam01` (frame 12–19, `0.75 deg` > `0.5 deg`, mã `SNS`):** kiểm tra residual xác nhận trên `cam01` cả xe đỗ (`2.31 -> 13.40 px`) lẫn xe chạy (`2.08 -> 12.41 px`) cùng nhảy ~11 px từ frame 12, trong khi `cam03` (`2.29–2.62 px`) và `cam05` (`2.09–2.18 px`) hoàn toàn ổn định.
2. **`implied_speed` (`95 m/s`, `91 m/s`) và `abrupt_acceleration` (`946.6 m/s²`, `943.3 m/s²`) trên `track 3` & `track 8` (frame 14–15, mã `LBL`):** đối chiếu tọa độ xác nhận **ID swap** giữa xe đỗ `track 3` `(18.91, -6.07)` và xe chạy `track 8` `(14.28, 1.79) -> (13.63, 1.77)` tại bước frame `14 -> 15`.

## 4. Quyết định bàn giao và điều kiện

Quyết định được khoanh vùng theo **đơn vị nhỏ nhất** (chi tiết tại [ket-qua/qc6.csv](../../ket-qua/qc6.csv) và [ket-qua/decision.md](../../ket-qua/decision.md)):

- **`sequence_01`:** **Rework** `cam03` frame 8–19 (`SNS`, hiệu chỉnh extrinsic về `<= 0.5 deg`) và `track 3` frame 10–19 (`LBL`, sửa `size_cv <= 0.05`); các camera/track còn lại **Release**.
- **`sequence_02`:** **Rework** `track 7` frame 18–19 và `track 9` frame 19 (`LBL`, chỉnh lại vị trí và bề rộng cuboid); cả 3 camera (`1.60–3.06 px`) và các track còn lại **Release**.
- **`sequence_03`:** **Rework** `cam05` frame 0–9 (`SNS`/`PRC`, đồng bộ lại timestamp về gap `<= 6.0 px`), `track 2` frame 6–9 (`LBL`, sửa yaw lật `180°`) và cặp `track 4, 6` frame 11–12 (`LBL`, nối lại ID swap); `cam01`, `cam03` và các track còn lại **Release**.
- **`sequence_04`:** **Rework** `track 5` frame 0–19 (`LBL`, sửa chiều dài từ `9.50 m` về đúng thân xe) và xóa ghost box `track 90` frame 4–11 (`LBL`/`MDL`); cả 3 camera (`1.79–3.08 px`) và các track còn lại **Release**.
- **`sequence_05` (hold-out):** **Rework** `cam01` frame 12–19 (`SNS`, hiệu chỉnh extrinsic `0.75 deg` về `<= 0.5 deg`) và cặp `track 3, 8` frame 14–15 (`LBL`, sửa ID swap); `cam03`, `cam05` và các track còn lại **Release**.

## 5. Tổng hợp đóng góp và trình bày

- Chi tiết đóng góp cá nhân và 3 câu Exit ticket của từng thành viên nằm trong 5 tệp `report/team/<MSSV>_<HoTen>.md` (`2A202603083`, `2A202603178`, `2A202603213`, `2A202603025`, `2A202603039`).
- Bộ 5 slide trình bày (không chứa ảnh dữ liệu) được xuất tại [ket-qua/present.pdf](../../ket-qua/present.pdf).
