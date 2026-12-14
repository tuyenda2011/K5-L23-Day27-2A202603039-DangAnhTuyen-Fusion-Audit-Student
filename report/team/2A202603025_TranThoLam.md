# Báo cáo cá nhân — TranThoLam-2A202603025

## 1. Thông tin thành viên

- Họ tên: Trần Thọ Lâm
- MSSV: 2A202603025
- Email: 26ai.lamtt@vinuni.edu.vn
- Bí danh & vai trò trong nhóm: P4 — Trưởng QC (lập `ket-qua/qc6.csv`, viết `ket-qua/decision.md`, nạp và phụ trách CVAT `sequence_03`, rà soát con số cho từng nhận định)

## 2. Phần việc phụ trách và đóng góp cụ thể

- **Ngưỡng đã đề xuất và con số làm căn cứ:** Phối hợp với P1 rà soát phân bố 41 track (808 cuboid-frame) từ `track_health_01..04.csv` để chốt bộ ngưỡng Nhánh B trong `thresholds.yaml`, tiêu biểu như `moving_px: 6.0` (240 gap camera-frame có median `0.247 px`, P95 `4.470 px`, tách biệt rõ đoạn `sequence_03` `cam05` frame 0–9 có median gap `9.665 px`) và `v_max_car_ms: 50` (767 bước có P99 `13.623 m/s`, tách biệt 2 bước nhảy vọt `84.444` và `84.458 m/s` tại `sequence_03`).
- **Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao):** Đối chiếu kết quả xác nhận CVAT của nhóm trên `sequence_04`, frame `5`, `cam01`, `track 5` (cờ `size_plausible`): **Đúng cờ (`LBL`)**, vì cuboid được gán dài tới `9.50 m` trong khi cụm điểm LiDAR thực tế chỉ tập trung trong khoảng `[-2.85, +2.85] m` (`5.70 m`), khiến hộp chiếu trên `cam01` rộng `155.5 px`, dư `47.8 px` (`44.4%`) so với thân xe thật `107.7 px`. Đồng thời đã nâng cấp CVAT local lên `v2.85.0` và nạp thành công task `sequence_03` (10 track) để sẵn sàng kiểm chứng các cờ của `sequence_03`.
- **Một lần đổi ý khi thấy số liệu mới:** Ban đầu dự định đánh trạng thái **Rework** ngay cho `sequence_01` (`cam03`) và `sequence_03` (`cam05`) dựa trên bảng residual cao (`18.71 px` và `12.48 px`). Tuy nhiên khi đối chiếu `audit_log.csv` (mới ghi nhận 2 lượt mở ảnh trên `sequence_04`, còn `sequence_01..03` mới dừng ở cờ tự động và số liệu `load_context`), đã chuyển toàn bộ các tổ hợp chưa xác nhận CVAT sang trạng thái **Hold** kèm điều kiện mở ảnh định lượng cụ thể trong `qc6.csv` và `decision.md` để tuân thủ đúng nguyên tắc kiểm định.
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:** So sánh độ lệch hình chiếu trung vị giữa **xe đỗ** và **xe chạy** trên cùng camera và cùng khoảng frame: nếu cả xe đỗ lẫn xe chạy cùng lệch một khoảng tương đương nhau (như `sequence_01` `cam03` frame 8–19: xe đỗ `18.71 px`, xe chạy `20.53 px`, chênh lệch chỉ `1.82 px`) thì đó là **lệch calibration (`SNS`)**; ngược lại nếu xe đỗ vẫn khớp ảnh còn xe chạy bị lệch lớn theo vận tốc (như `sequence_03` `cam05` frame 0–9: xe đỗ `1.93 px`, xe chạy `12.48 px`, chênh lệch `10.55 px`) thì đó là **lệch đồng bộ thời gian (`SNS`/`PRC`)**.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/` và `report/team/`:
  - `ket-qua/qc6.csv`: Hoàn thiện đầy đủ 15 dòng tổ hợp `camera × sequence` (`sequence_01..05` × `cam01, cam03, cam05`), phân loại đúng `verdict` (`Rework` cho `sequence_04`, `Hold` có điều kiện cho `sequence_01..03`, `Hold` với `sync_signature=chua_kiem` và `main_root_cause=chua_kiem` cho `sequence_05`).
  - `ket-qua/decision.md`: Lập bảng quyết định bàn giao theo đơn vị nhỏ nhất (từng camera/đoạn frame/track), gắn mỗi nhận định với ít nhất một con số định lượng và điều kiện nghiệm thu rõ ràng.
  - `report/team/2A202603025_TranThoLam.md`: Báo cáo cá nhân và trả lời đầy đủ 3 câu Exit ticket.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng nằm ở **lệch đồng bộ thời gian (timestamp offset / clock skew)** giữa ảnh camera và dữ liệu LiDAR/nhãn 3D (mã nguyên nhân **`SNS`** hoặc **`PRC`**). Vì xe đỗ có vận tốc $v \approx 0$ nên vị trí không đổi dù thời điểm chụp lệch nhau, còn xe đang chạy di chuyển được quãng đường $\Delta s = v \cdot \Delta t$ trong khoảng trễ $\Delta t$, làm hộp 3D chiếu lên ảnh bị trượt khỏi thân xe tỷ lệ thuận với vận tốc.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Vì `sequence_05` đóng vai trò là tập kiểm tra độc lập (**hold-out test set**). Nếu tinh chỉnh lại ngưỡng sau khi đã xem kết quả hoặc cờ trên `sequence_05`, bộ kiểm tra sẽ bị rò rỉ dữ liệu và quá khớp (overfitting) vào tập mẫu hiện tại, làm mất tính khách quan khi đánh giá khả năng tổng quát hóa và tỷ lệ báo động giả của bộ luật trên dữ liệu mới.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là: **(1) Tráo nhãn track ID (ID swap)** giữa hai xe khác nhau ở hai frame liên tiếp khiến tâm hộp nhảy quãng đường lớn trong $0.1\text{ s}$ (như cặp `track 4` và `track 6` ở `sequence_03` frame 11–12 đạt `84 m/s`), hoặc **(2) Lỗi nhảy tọa độ / kích thước tâm cuboid (position jump / annotation glitch)** ở một frame đơn lẻ. Một lượt mở ảnh duy nhất tại **frame xảy ra bước nhảy (và đối chiếu frame ngay trước đó trên cùng camera)** sẽ phân biệt ngay: nếu thấy hai xe thật hoán đổi mã ID cho nhau thì là **ID swap**, còn nếu chỉ một xe có hộp 3D bật ra khỏi cụm điểm LiDAR thật của chính nó rồi quay lại thì là **lỗi nhảy tọa độ nhãn**.
