# Quyết định nghiệm thu QC 5 · Nhóm 40

- **Mã lô:** `NHOM40-DAY24-V1` (5 phần việc `L1–L5`, tổng 30 frame)
- **Bộ snapshot khóa chuẩn (`v1`):** `ket-qua/snapshots/r2_L1_K2.csv` .. `r2_L5_K2.csv` (tổng **474 cuboid**, trong đó 100% trong bán kính `<= 50 m`)
- **Phiên bản guideline áp dụng:** `guideline_v1.md` (đã áp dụng `ĐX-01`, `ĐX-02`, `ĐX-03` và **Đơn A**)
- **Người ký & thời điểm:** Hạnh (QA Lead) · 2026-12-10

## Tổng hợp kết quả lấy mẫu & quét frame

### 1. Mẫu cuboid (`ket-qua/qc5.csv`)
- **Tổng số cuboid duy nhất đã kiểm:** **60** (hạn ngạch yêu cầu `>= 60`)
- **Phân bổ phần việc:** `L1=12`, `L2=12`, `L3=12`, `L4=12`, `L5=12` (mỗi phần `>= 10`)
- **Độ phủ lớp & dải:** `Car=44`, `Cyclist=10`, `Pedestrian=4`, `Truck=1`, `Bus=1`; **20 hộp** ở frame mật độ cao (frame bẫy `>= 6`); **26 hộp** ở dải `30–50 m`.
- **Kết quả lỗi trong mẫu:**
  - Lỗi nặng: **0**
  - Lỗi chính: **0** (`0/60 = 0,0%`, ngưỡng cho phép `<= 5%`; khoảng tin cậy Wilson 95% ≈ `0,0%–6,0%`)
  - Lỗi nhẹ: **0**
  - Ca chờ phân xử (`ambiguous_pending=yes`): **0**

### 2. Quét frame tìm vật thiếu E5 (`ket-qua/qc5-frames.csv`)
- **Danh sách frame quét:** **5 frame** (`s04f54`, `s04f45`, `s04f55`, `s03f40`, `s03f41` — đủ `>= 1` frame mỗi phần việc `L1–L5`, ưu tiên frame thưa hộp).
- **Số frame đã quét:** `5/5`
- **Số frame có E5 xác minh:** `0/5` (`E5 nặng <= 30 m = 0`, `E5 chính 30–50 m = 0`, chờ phân xử = `0`).

## Kết luận quyết định

- **Quyết định lô:** **RELEASE**
- **Căn cứ theo thứ tự luật QC 5:**
  1. Đã đối chiếu đúng phiên bản `guideline_v1.md` và bộ snapshot `v1` khóa trước kiểm tra.
  2. Không có lỗi nặng trong mẫu (`0`) và không có E5 nặng xác minh khi quét frame (`0`).
  3. Đủ hạn ngạch `60/60` mẫu, đủ phần việc (`12/phần`), đủ frame bẫy (`20`), có `Truck`/`Bus` (`2`) và dải `30–50 m` (`26`).
  4. Tỷ lệ lỗi chính `0/60 = 0,0% <= 5%`; không còn frame chưa quét hay ca chờ phân xử.
