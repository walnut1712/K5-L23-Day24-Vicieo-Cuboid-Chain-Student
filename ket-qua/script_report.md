# Báo cáo Script kiểm tự động (`ket-qua/checks.py`) · Nhóm 40

## 1. Danh sách luật trong `ket-qua/checks.py` (7 luật)

| Luật | Hàm | Mã lỗi | Mô tả ngưỡng đo |
| --- | --- | --- | --- |
| `R_DAY` | `rule_day` | `E2` | `|z_đáy - z_mặt_đường| > 0,30 m` (starter) |
| `R_SIZE` | `rule_size` | `E3` | Vòng 1: ngoài Bảng 4.3 `±15%`. Vòng 2 (Đơn A): siết `±5%` (`Car/Truck/Bus`) và `±10%` (`Ped/Cyc`) trong `<= 30 m` |
| `R_PTS` | `rule_pts` | `E6` | Số điểm LiDAR trong hộp `< 5` điểm (starter) |
| `R_HEADING_PCA` | `rule_heading_pca` | `E1` | Yaw lệch `> 30°` so với trục chính SVD cụm điểm (`>= 15` điểm trên mặt đường, tỷ lệ kỳ dị `s0/s1 >= 1,25`) |
| `R_OVERLAP` | `rule_overlap` | `E6` | Hai cuboid lân cận có `BEV-IoU > 0,30` |
| `R_GHOST_GROUND` | `rule_ghost_ground` | `E6` | Hộp có `>= 5` điểm nhưng `< 3` điểm cao hơn mặt đất `0,25 m` |
| `R_HEADING_FLOW` | `rule_heading_flow` | `E1` | Xe có yaw ngược chiều `> 135°` so với xe cùng dải làn (`|v| <= 1,8 m`, `|u| >= 3,0 m`) |

## 2. Kết quả đo `scripts/script_eval.py` · Vòng 1 (so trên `_T` và `_K1`)

- **Tổng hợp Vòng 1:** `audit_so_duoc = 87` (`audit_ngoai_mau = 0`), `co = 222`, `khop = 85`
  - **Recall tổng:** `85 / 87 = 0,977` (**97,7%**)
  - **Precision tối thiểu tổng:** `85 / 222 = 0,383` (**38,3%**)

### Theo mã lỗi (Vòng 1)

| Mã lỗi | Audit (`mẫu số`) | Cờ script (`mẫu số P`) | Khớp (`tử số`) | Recall (`tử/mẫu`) | Precision tối thiểu (`tử/mẫu`) |
| --- | ---: | ---: | ---: | ---: | ---: |
| `E1` | 22 | 150 | 20 | `20/22 = 0,909` | `20/150 = 0,133` |
| `E2` | 45 | 52 | 45 | `45/45 = 1,000` | `45/52 = 0,865` |
| `E3` | 3 | 3 | 3 | `3/3 = 1,000` | `3/3 = 1,000` |
| `E6` | 17 | 17 | 17 | `17/17 = 1,000` | `17/17 = 1,000` |
| `E4, E5, E7, E8` | 0 | 0 | 0 | `null` (không có audit) | `null` (không phát cờ) |

### Theo từng luật (Vòng 1)

| Luật | Số cờ | Khớp audit | Precision tối thiểu | Nhận xét |
| --- | ---: | ---: | ---: | --- |
| `R_DAY` | 52 | 45 | `45/52 = 0,865` | Bắt `100%` lỗi E2; 7 cờ dư chủ yếu ở xe đỗ sát vỉa hè. |
| `R_SIZE` | 3 | 3 | `3/3 = 1,000` | Bắt chính xác tuyệt đối các hộp vượt ngưỡng kích thước. |
| `R_PTS` | 13 | 13 | `13/13 = 1,000` | Không cờ nhầm trong dữ liệu Vòng 1. |
| `R_GHOST_GROUND` | 4 | 4 | `4/4 = 1,000` | Bổ sung tốt cho `R_PTS` để lọc hộp ma nằm bệt trên nền đất. |
| `R_HEADING_PCA` | 29 | 20 | `20/29 = 0,690` | Bắt hiệu quả lỗi lệch hướng `E1`; 9 cờ dư rơi vào cụm xe quét một bên (L-shape). |
| `R_HEADING_FLOW` | 127 | 3 | `3/127 = 0,024` | Precision thấp vì xe làn ngược chiều / xe đỗ song song quay ngược đầu bị cờ nhầm. |
| `R_OVERLAP` | 0 | 0 | `null` | Không có hộp chồng `BEV-IoU > 0,30` sau bước T; đã kiểm tra trên ca tự tạo hợp lệ. |

## 3. Minh họa 3 cờ đúng & 2 cờ nhầm (đã mở kiểm bằng `scripts/bev_viz.py` vào `ket-qua/bev/r1_L5_T`)

### 3 ví dụ cờ đúng (`khop_audit = 1`)
1. `r1_L1_T.csv` · `s03f05` · `#5498` (`Car`): `R_DAY` gắn cờ `E2` — đáy hộp cao hơn mặt đường xung quanh; khớp nhật ký của `Ngan` (K1).
2. `r1_L1_T.csv` · `s03f24` · `#5508` (`Car`): `R_HEADING_PCA` gắn cờ `E1` — yaw của hộp lệch > 30° so với trục dài cụm điểm thân xe; khớp nhật ký sửa hướng.
3. `r1_L1_T.csv` · `s04f54` · `#5530` (`Car`): `R_PTS` gắn cờ `E6` — hộp có `< 5` điểm LiDAR; khớp nhật ký xóa hộp ma.

### 2 ví dụ cờ nhầm (`khop_audit = 0`, kiểm trên BEV)
1. `r1_L1_T.csv` · `s01f16` · `#5481` (`Car`, `x=-0,59 m, y=20,01 m, yaw=4,69 rad`): Bị `R_HEADING_FLOW` gắn cờ `E1` do thẳng hàng dọc (`|v| <= 1,8 m`) với xe `#5485` (`x=-0,38 m, y=34,48 m, yaw=1,57 rad`) ở làn đối diện; kiểm BEV + camera xác nhận hai xe đi hai chiều ngược nhau, không bị ngược đầu.
2. `r1_L1_K1.csv` · `s01f16` · `#5485` (`Car`): `R_HEADING_PCA` gắn cờ nhầm `E1` vì xe ở khoảng `34,5 m` chỉ có điểm LiDAR tập trung ở một góc cản sau (phân bố chữ L) làm trục SVD lệch khỏi hướng thật của thân xe.

## 4. Kết quả đo `scripts/script_eval.py` · Vòng 2 (Cổng QC + Đơn A)

- **Tổng hợp Vòng 2 (`schedule_r2.csv`):** `audit_so_duoc = 19`, `co = 129`, `khop = 9`
  - **Recall tổng:** `9 / 19 = 0,474` · **Precision tối thiểu:** `9 / 129 = 0,070`
- **Giải thích theo mã lỗi & nguyên nhân các giá trị `null`:**
  - `E2` (`R_DAY`): `4 / 4` → **Recall = `1,000`**, **Precision = `1,000`** (Cổng QC bắt sạch 100% lỗi đáy phát sinh).
  - `E3` (`R_SIZE` theo Đơn A): `5 / 5` → **Recall = `1,000`**, **Precision = `1,000`** (sau khi siết `±5%`/`±10%` trong `<= 30 m`, bắt trọn 5/5 hộp sai kích thước).
  - `E1`: `0` dòng audit (`recall = null` do mẫu số audit = 0 — Vòng 2 nhóm đã sửa hết E1 ở lượt T nhờ `ĐX-02`), `120` cờ (`precision = 0,0`) đều từ `R_HEADING_FLOW` ở xe ngược chiều/đỗ.
  - `E7` (5 dòng audit) & `E8` (5 dòng audit): `0` cờ (`recall = 0,0`, `precision = null` do mẫu số cờ = 0) vì `checks.py` chưa có luật kiểm lệch tâm `R_CENTER` và thuộc tính `occluded` cần ảnh camera để xác minh.
