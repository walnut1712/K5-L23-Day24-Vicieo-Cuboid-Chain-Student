# Báo cáo đối chiếu Gold & Hiệu suất · Nhóm 40

- **Bộ snapshot khóa chuẩn (`v1`):** `ket-qua/snapshots/r2_L1_K2.csv` .. `r2_L5_K2.csv` (30 frame, **474 cuboid**).
- **Nguồn đối chiếu Gold:** Tập Gold tự xây dựng của nhóm từ point cloud LiDAR `Data-VF` (lưu cục bộ tại `local/gold_v1_ref.csv` gồm **478 cuboid**, không đẩy tệp Gold thô lên fork theo `RULE.md`).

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

## 2. Kết quả đối chiếu Gold (`v1` vs `local/gold_v1_ref.csv`)

| Chỉ số đối chiếu Gold (`v1`) | Số Gold | TP / FP / FN | Giá trị đo | Điểm / Ngưỡng Rubric |
| --- | ---: | --- | ---: | --- |
| F1 lớp `Car` | 383 | 380 / 0 / 3 | **`0,9961`** | Ngưỡng ghép `BEV-IoU >= 0,50` |
| F1 lớp `Truck` | 1 | 1 / 0 / 0 | **`1,0000`** | Ngưỡng ghép `BEV-IoU >= 0,50` |
| F1 lớp `Bus` | 2 | 2 / 0 / 0 | **`1,0000`** | Ngưỡng ghép `BEV-IoU >= 0,50` |
| F1 lớp `Cyclist` | 77 | 76 / 0 / 1 | **`0,9935`** | Ngưỡng ghép `BEV-IoU >= 0,50` |
| F1 lớp `Pedestrian` | 15 | 15 / 0 / 0 | **`1,0000`** | Ngưỡng ghép `BEV-IoU >= 0,50` |
| **F1 trung bình có trọng số** | **478** | **474 / 0 / 4** | **`0,9958`** | Tăng từ `0,8259` (`r0`) → `0,9937` (`v0`) → **`0,9958`** (`v1`) |
| Số ca ngược đầu (`> 90°`) | — | — | **`0` ca** | Đạt mức tối đa (`0` ca = 4 điểm) |
| Sai số đáy TB & kích thước TB | — | — | **`0,092 m`** · **`0,0%`** | Đạt ngưỡng `<= 0,20 m` & `<= 15%` (`r0` là `0,214 m`) |
| Cặp `E7` (`BEV-IoU ∈ [0,50; 0,70)`) | — | — | **`42` cặp** | `8,9%` trên `474` cặp ghép (lệch tâm nhẹ so cụm điểm) |

## 3. Chuyển tiếp kiểm chéo (`T → K1 → K2`) & 3 nhận xét có số

- **Chuyển tiếp nội bộ đã xác minh qua hai vòng nhật ký (`audit_log_r1.csv` & `audit_log_r2.csv`):**
  - Tổng ca **bắt thật (`sai → đúng`)**: `87` ca ở Vòng 1 + `19` ca ở Vòng 2 = **`106` ca**.
  - Ca **K1 gây thêm (`dung → sai`, `nguon_loi=K1`)**: **`5` ca** ở Vòng 1 (1 ca/mỗi K1 đều thuộc lỗi `E2` lệch đáy z), giảm về **`0` ca** ở Vòng 2 nhờ Cổng QC `R_DAY`.
- **3 nhận xét có số:**
  1. **Lỗi còn sót sau `v1` khi đối chiếu Gold:** Có `42/474` cặp ghép (`8,9%`) rơi vào dải `BEV-IoU` `[0,50; 0,70)` (lỗi `E7` lệch tâm nhẹ so với trọng tâm cụm điểm LiDAR do `checks.py` chưa có luật `R_CENTER`) và `4` cụm điểm dày chưa có hộp (`FN = 4`: `3` `Car` ở `s01f14`, `s01f25`, `s01f27` và `1` `Cyclist` ở `s01f49`).
  2. **Thao tác kiểm dễ gây thêm lỗi & cách phòng tránh:** Trong Vòng 1 có `5` lần K1 vô tình làm lệch đáy hộp `> 0,30 m` (`nguon_loi=K1`) khi kéo chỉnh ở view Front/Top thay vì giữ lòng hộp ở view Side; áp dụng bắt buộc Cổng QC `R_DAY` trước khi chuyền giúp giảm lỗi K1 gây thêm từ `5` xuống `0` ca (`-100%`), và hạ sai số đáy TB từ `0,214 m` (`r0`) xuống `0,092 m` (`v1`).
  3. **Ca pre-label sai/giữ nguyên qua nhiều lượt:** Tổng cộng có `27/87` dòng lỗi ở Vòng 1 (`31,0%`) có `nguon_loi=PL` bị Tác giả giữ nguyên từ `r0` (ví dụ `s01f25 #5366` giữ qua cả `T` và `K1` đến cuối Vòng 1 mới bị `R_PTS` loại ở Vòng 2), chứng tỏ **đồng thuận giữa các lượt chưa chắc là đúng** nếu thiếu đối chiếu cụm điểm LiDAR và Gold.
