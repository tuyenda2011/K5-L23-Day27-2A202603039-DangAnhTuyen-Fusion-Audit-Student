# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): DangAnhTuyen
- Lớp / Level: L23
- Nhánh thực hiện: B
- Repo nhóm: `K5-L23-DAY27-DangAnhTuyen-FusionAudit`

## Thành viên

Điền đầy đủ thành viên (4–5 người). Dùng cột `Bí danh` (`P1` … `P5`) khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`.

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
|   1 | Nguyễn Thanh Quang  | 2A202603083 | 26ai.quangnt@vinuni.edu.vn | P1      | Trưởng guideline (chốt ngưỡng `thresholds.yaml`, ghi lý do từ phân bố) |
|   2 | Nguyễn Cao Ngọc Đức | 2A202603178 | 26ai.ducncn@vinuni.edu.vn  | P2      | Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ tên tệp) |
|   3 | Lê Trung Tá         | 2A202603213 | 26ai.talt@vinuni.edu.vn    | P3      | Trưởng nhật ký (`audit_log.csv`, giữ quỹ 30 lượt) |
|   4 | Trần Thọ Lâm        | 2A202603025 | 26ai.lamtt@vinuni.edu.vn   | P4      | Trưởng QC (`qc6.csv`, kiểm mỗi nhận định có một con số) |
|   5 | Đặng Anh Tuyền      | 2A202603039 | 26ai.tuyenda@vinuni.edu.vn | P5      | Điều phối (giữ giờ, 5 slide) |

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

## Phân công công việc cụ thể

- **P1 · Nguyễn Thanh Quang (`2A202603083`) — Trưởng guideline · CVAT `sequence_01`:**
  - Nạp `sequence_01` lên CVAT local; mở frame 0 làm quen cho cả nhóm ghi nhận T1.
  - Đọc phân bố `ket-qua/track_health_01..04.csv`, chốt 6 ngưỡng kèm `# lý do:` vào `ket-qua/thresholds.yaml` (giữ `calib_deg: 0.5`).
  - Soi cờ CVAT cho `sequence_01`, báo kết quả cho P3 ghi log và P2 điền `flags_01.csv`; hỗ trợ P3 nhận xét ngưỡng/sequence sạch trong `check_report.md`.
  - Viết báo cáo cá nhân `report/team/2A202603083_NguyenThanhQuang.md` (đủ 3 câu Exit ticket) và soát slide 1.

- **P2 · Nguyễn Cao Ngọc Đức (`2A202603178`) — Người chạy lệnh · CVAT `sequence_02`:**
  - Nạp `sequence_02` lên CVAT local; chạy `python -m labkit --health sequence_01..04` xuất `ket-qua/track_health_01..04.csv`.
  - Viết thêm 2 luật mới trong `scripts/fusion_checks_l2.py` theo `rule_template()` (Nhánh B) trước khi khóa tag `lock-d27`; chạy `scripts/fusion_checks_l2.py` ra `ket-qua/flags_01..04.csv`; soi cờ `sequence_02` và gom kết quả soi của cả nhóm điền cột `checked`/`correct`.
  - Chạy `labkit --checkpoint` từng mốc; phút 80 commit, gắn và push tag `lock-d27`; chạy hold-out 1 lần ra `ket-qua/flags_holdout.csv`; phút 135 chạy `--checkpoint submit` và push bản cuối.
  - Viết báo cáo cá nhân `report/team/2A202603178_NguyenCaoNgocDuc.md` (đủ 3 câu Exit ticket).

- **P3 · Lê Trung Tá (`2A202603213`) — Trưởng nhật ký · CVAT `sequence_05`:**
  - Là người duy nhất ghi `ket-qua/audit_log.csv` (đủ `track_id`, `reason`, `finding`; giữ quỹ tối đa 30 lượt toàn nhóm, tối đa 3 lượt/track, tối đa 10 lượt/sequence).
  - Tổng hợp `ket-qua/check_report.md` (bảng precision dạng `đúng/đã xem`, bảng độ lệch trung vị px xe đỗ / xe chạy theo từng camera cho Nhánh B để tách calibration và đồng bộ).
  - Nạp `sequence_05` lên CVAT local sau phút 80 nếu còn quỹ mở ảnh để kiểm chứng cờ hold-out.
  - Viết báo cáo cá nhân `report/team/2A202603213_LeTrungTa.md` (đủ 3 câu Exit ticket) và soát slide 2–3.

- **P4 · Trần Thọ Lâm (`2A202603025`) — Trưởng QC · CVAT `sequence_03`:**
  - Nạp `sequence_03` lên CVAT local; hỗ trợ P1 rà soát phân bố `track_health_01..04.csv`.
  - Soi cờ CVAT cho `sequence_03`, báo kết quả cho P3 ghi log và P2 điền `flags_03.csv`.
  - Lập `ket-qua/qc6.csv` (camera × sequence, gán mã `LBL`/`MDL`/`SNS`/`PRC`) và viết `ket-qua/decision.md` (quyết định theo đơn vị nhỏ nhất, có điều kiện rõ cho mọi Hold/Rework); soát để mỗi nhận định có một con số.
  - Viết báo cáo cá nhân `report/team/2A202603025_TranThoLam.md` (đủ 3 câu Exit ticket) và soát slide 5.

- **P5 · Đặng Anh Tuyền (`2A202603039`) — Điều phối · CVAT `sequence_04`:**
  - Tạo fork công khai đúng tên mẫu, mời cả nhóm làm collaborator, hoàn thiện `TEAM.md` và canh các mốc giờ (15′, 40′, 80′, 95′, 135′).
  - Nạp `sequence_04` lên CVAT local; soi cờ CVAT cho `sequence_04`, báo kết quả cho P3 ghi log và P2 điền `flags_04.csv`.
  - Tổng hợp `report/team/group_report.md` và làm 5 slide `ket-qua/present.pdf` (không dán ảnh dữ liệu); điều phối trình bày và chất vấn.
  - Viết báo cáo cá nhân `report/team/2A202603039_DangAnhTuyen.md` (đủ 3 câu Exit ticket) và kiểm tra cả 5 thành viên nộp link fork lên LMS.

## Tiến độ & yêu cầu từng giai đoạn (T1–T6)

- **T1 (0–15′) · Ba nhân chứng:**
  - Hoàn thiện `TEAM.md` (thông tin nhóm, đủ 5 MSSV, ghi nhận frame 0 `sequence_01`).
  - Nạp `sequence_01..04` lên CVAT local (mỗi máy 1 sequence).
  - Tự kiểm (`P2`): `python -m labkit --checkpoint team`.
- **T2 (15–40′) · Sức khỏe track & chọn ngưỡng:**
  - Nộp `ket-qua/track_health_01..04.csv` (`P2`) và `ket-qua/thresholds.yaml` đủ 6 ngưỡng kèm `# lý do:`, giữ `calib_deg: 0.5` (`P1`).
  - Tự kiểm (`P2`): `python -m labkit --checkpoint thresholds`.
- **T3 (40–80′) · Chạy kiểm tra, xác nhận cờ & KHÓA NGƯỠNG (mốc cứng phút 80):**
  - Nộp `ket-qua/flags_01..04.csv` có cột `checked`/`correct` (`P2`), `ket-qua/audit_log.csv` tối đa 30 lượt mở ảnh đủ `track_id`/`reason`/`finding` (`P3`), `ket-qua/check_report.md` có bảng precision dạng `đúng/đã xem` và số px xe đỗ vs xe chạy (`P3`, `P1`).
  - Tự kiểm (`P2`): `python -m labkit --checkpoint flags` → commit → gắn và push tag `lock-d27` **trước khi chạy `sequence_05`**.
- **T4 (80–95′) · Sequence kiểm tra (`sequence_05`):**
  - Chạy `fusion_checks_l2.py` đúng **1 lần** không sửa ngưỡng ra `ket-qua/flags_holdout.csv` (`P2`); nếu còn quỹ mở ảnh thì `P3` soi trên CVAT và ghi tiếp `audit_log.csv`.
  - Tự kiểm (`P2`): `python -m labkit --checkpoint holdout`.
- **T5 (95–135′) · Phiếu QC 6, quyết định & báo cáo (mốc cứng phút 135):**
  - Nộp `ket-qua/qc6.csv`, `ket-qua/decision.md` (`P4`); `ket-qua/present.pdf` 5 slide không dán ảnh dữ liệu, `report/team/group_report.md` (`P5`); đủ 5 báo cáo cá nhân `report/team/MSSV_HoTen.md` kèm 3 câu Exit ticket (cả 5 thành viên).
  - Tự kiểm (`P2`): `python -m labkit --checkpoint submit` trả về `0` → commit & push.
- **T6 (135–180′) · Trình bày & nộp LMS:**
  - Trình bày 5 slide (6′) + chất vấn (3′), mỗi kết luận gắn với 1 con số trong hồ sơ nhóm.
  - Kiểm tra fork công khai bằng cửa sổ ẩn danh và **cả 5 thành viên tự nộp URL fork lên LMS** trước deadline `GMT+7`.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: 4 (sequence_01, frame 0; tốc độ median đo từ nhãn 0,36 m/s). Người dùng xác nhận T1 ngày 14/12/2026.
- Xe chạy track: 7 (sequence_01, frame 0; tốc độ median đo từ nhãn 13,05 m/s). Người dùng xác nhận T1 ngày 14/12/2026.
- Nhân chứng đang bất đồng (nếu có): người dùng xác nhận "Cả ba nguồn khớp trên cả ba camera" (cam01/cam03/cam05, frame 0, ngày 14/12/2026); không ghi nhận bất đồng tại lượt T1 này. Job local: http://localhost:8080/tasks/40/jobs/44?frame=0. Đây là lượt làm quen, không tính quỹ 30 lượt; xác nhận frame 0 không thay thế việc kiểm các cờ ở frame sau.

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
