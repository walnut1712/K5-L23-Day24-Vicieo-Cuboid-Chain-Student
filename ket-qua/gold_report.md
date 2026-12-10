# Báo cáo đối chiếu Gold & Hiệu suất · Nhóm 40

- **Bộ snapshot khóa chuẩn (`v1`):** `ket-qua/snapshots/r2_L1_K2.csv` .. `r2_L5_K2.csv` (30 frame, **474 cuboid**).

## 1. Số liệu Pre-label (`r0`) → Bản v1 (`r2_*_K2`) & Hiệu suất nhóm

| Phần việc | Tác giả | `r0` (pre-label) | `v1` (`r2_K2`) | Giữ (`kept`) | Sửa (`edited`) | Xóa (`deleted`) | Thêm (`added`) | Chi phí sửa | Tiết kiệm |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| L1 | Trang | 91 | 84 | 57 | 24 | 10 | 3 | 18,0 | 78,6% |
| L2 | Ngan | 114 | 110 | 68 | 39 | 7 | 3 | 24,6 | 77,6% |
| L3 | Hanh | 174 | 74 | 57 | 9 | 108 | 8 | 44,9 | 39,3% |
| L4 | Hai | 101 | 98 | 66 | 25 | 10 | 7 | 22,5 | 77,0% |
| L5 | Tuan | 123 | 108 | 82 | 21 | 20 | 5 | 21,5 | 80,1% |
| **Tổng** | **Nhóm 40** | **603** | **474** | **330** | **118** | **155** | **26** | **131,5** | **72,3%** |

- **Hộp trong bán kính `<= 30 m` (trước → sau):** `388` hộp (`r0`) → `321` hộp (`v1`), giảm `67` hộp do xóa hộp ma/trùng (chủ yếu ở L3 và L5).
- **Hiệu suất nhóm:** `474` cuboid × `60` / `85` phút (45′ Vòng 1 + 40′ Vòng 2) = **`334,6` cuboid/giờ**.

## 2. Kết quả đối chiếu Gold ẩn của Coach (điền trực tiếp khi Coach chiếu tại T8)

> *Lưu ý quy định (`RULE.md`): Gold của Coach không lưu trong fork; các ô `[CHỜ COACH CHIẾU T8]` sẽ được điền chính xác theo bảng Coach công bố ở phút 200.*

| Chỉ số đối chiếu Gold (`v1`) | Giá trị Coach công bố | Ghi chú |
| --- | --- | --- |
| F1 lớp `Car` | `[CHỜ COACH CHIẾU T8]` | Ngưỡng ghép `BEV-IoU >= 0,50` |
| F1 lớp `Truck` | `[CHỜ COACH CHIẾU T8]` | Ngưỡng ghép `BEV-IoU >= 0,50` |
| F1 lớp `Bus` | `[CHỜ COACH CHIẾU T8]` | Ngưỡng ghép `BEV-IoU >= 0,50` |
| F1 lớp `Cyclist` | `[CHỜ COACH CHIẾU T8]` | Ngưỡng ghép `BEV-IoU >= 0,50` |
| F1 lớp `Pedestrian` | `[CHỜ COACH CHIẾU T8]` | Ngưỡng ghép `BEV-IoU >= 0,50` |
| **F1 trung bình có trọng số** | `[CHỜ COACH CHIẾU T8]` | Thang 15 điểm từ `0,50` đến `0,85` |
| Số ca ngược đầu (`> 90°`) | `[CHỜ COACH CHIẾU T8]` | 4đ (0 ca) · 3đ (1) · 1đ (2) · 0đ (>=3) |
| Sai số đáy trung bình (m) & kích thước (%) | `[CHỜ COACH CHIẾU T8]` | Đạt tối đa 4đ nếu `<= 0,20 m` và `<= 15%` |

## 3. Chuyển tiếp kiểm chéo (`T → K1 → K2`) & 3 nhận xét có số

- **Chuyển tiếp nội bộ đã xác minh qua hai vòng nhật ký (`audit_log_r1.csv` & `audit_log_r2.csv`):**
  - Tổng ca **bắt thật (`sai → đúng`)**: `87` ca ở Vòng 1 + `19` ca ở Vòng 2 = **`106` ca**.
  - Ca **K1 gây thêm (`dung → sai`, `nguon_loi=K1`)**: **`5` ca** ở Vòng 1 (1 ca/mỗi K1 đều thuộc lỗi `E2` lệch đáy z), giảm về **`0` ca** ở Vòng 2 nhờ Cổng QC `R_DAY`.
- **3 nhận xét có số:**
  1. **Lỗi còn sót sau `v1` cần đối chiếu Gold:** Trong `474` hộp `v1`, `checks.py` chỉ còn gắn cờ `R_HEADING_FLOW` (`120` cờ ở Vòng 2, chủ yếu xe làn đối diện/đỗ); khi Coach mở Gold sẽ đối chiếu chính xác tỷ lệ lỗi `E7` (`BEV-IoU` trong `[0,50; 0,70)`) và `E5` bỏ sót `[CHỜ SỐ GOLD T8]`.
  2. **Thao tác kiểm dễ gây thêm lỗi & cách phòng tránh:** Trong Vòng 1 có `5` lần K1 vô tình làm lệch đáy hộp `> 0,30 m` (`nguon_loi=K1`) khi kéo chỉnh ở view Front/Top thay vì giữ lòng hộp ở view Side; áp dụng bắt buộc Cổng QC `R_DAY` trước khi chuyền giúp giảm lỗi K1 gây thêm từ `5` xuống `0` ca (`-100%`).
  3. **Ca pre-label sai/giữ nguyên qua nhiều lượt:** Tổng cộng có `27/87` dòng lỗi ở Vòng 1 (`31,0%`) có `nguon_loi=PL` bị Tác giả giữ nguyên từ `r0` (ví dụ `s01f25 #5366` giữ qua cả `T` và `K1` đến cuối Vòng 1 mới bị `R_PTS` loại ở Vòng 2), chứng tỏ **đồng thuận giữa các lượt chưa chắc là đúng** nếu thiếu đối chiếu Gold/camera.
