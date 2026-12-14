# Báo cáo cá nhân — DangAnhTuyen-2A202603039

## 1. Thông tin thành viên

- Họ tên: Đặng Anh Tuyền
- MSSV: 2A202603039
- Email: 26ai.tuyenda@vinuni.edu.vn
- Bí danh & vai trò trong nhóm: P5 — Điều phối (giữ giờ, 5 slide, báo cáo nhóm, CVAT `sequence_04`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: *(bổ sung sau T2 từ `ket-qua/thresholds.yaml` và `track_health_01..04.csv`)*
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): *(bổ sung sau T3 khi soi `sequence_04`)*
- Một lần đổi ý khi thấy số liệu mới: *(bổ sung sau T3–T5)*
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So sánh độ lệch hình chiếu (px) giữa nhóm xe đỗ và xe chạy — nếu cả xe đỗ lẫn xe chạy lệch gần như nhau theo bước nhảy từ một frame là lỗi calibration (`calib_step`); nếu xe đỗ khớp còn xe chạy lệch tăng theo vận tốc là lỗi đồng bộ thời gian (`moving_only`).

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
