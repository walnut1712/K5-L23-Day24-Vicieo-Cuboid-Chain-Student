# Báo cáo điểm yếu và cải thiện v1 · Nhóm 40

Nguồn: `ket-qua/audit_log_r1.csv` (87 dòng) và `ket-qua/audit_log_r2.csv` (19 dòng, đổi chỗ K1/K2 theo `ket-qua/schedule_r2.csv`).

## Bảng tổng hợp Vòng 1 → Vòng 2 & Mức đạt mục tiêu cá nhân

| Thành viên | Chỉ số đo (cùng định nghĩa & đơn vị) | Vòng 1 (`r1`) | Mục tiêu Vòng 2 | Kết quả Vòng 2 (`r2`) | Tỷ lệ đạt mục tiêu `[0..1]` |
| --- | --- | ---: | ---: | ---: | ---: |
| Trang | Lỗi tác giả `T`/10 hộp ở L1 | `8 / 8,8 = 0,91` | `0,40` | `4 / 8,4 = 0,48` | `(0,48 - 0,91)/(0,40 - 0,91) =` **`0,843`** |
| Ngan | Lỗi `E2` tác giả `T`/10 hộp ở L2 | `6 / 11,3 = 0,53` | `0,20` | `1 / 11,0 = 0,09` | `(0,09 - 0,53)/(0,20 - 0,53) =` **`1,000`** |
| Hanh | Lỗi K1 bỏ lọt/10 hộp kiểm (`L2` v1 → `L1` v2) | `4 / 11,3 = 0,35` | `0,15` | `2 / 8,4 = 0,24` | `(0,24 - 0,35)/(0,15 - 0,35) =` **`0,550`** |
| Hai | Lỗi tác giả `T`/10 hộp ở L4 | `9 / 10,1 = 0,89` | `0,40` | `4 / 9,8 = 0,41` | `(0,41 - 0,89)/(0,40 - 0,89) =` **`0,980`** |
| Tuan | Lỗi `E2` tác giả `T`/10 hộp ở L5 | `16 / 11,7 = 1,37` | `0,40` | `1 / 10,8 = 0,09` | `(0,09 - 1,37)/(0,40 - 1,37) =` **`1,000`** |

- **Trung bình tỷ lệ đạt mục tiêu toàn nhóm:** `(0,843 + 1,000 + 0,550 + 0,980 + 1,000) / 5 =` **`0,875`** (**87,5%**, tương ứng `6,12 / 7` điểm cải thiện theo Rubric).

## Thay đổi vai & bối cảnh Vòng 2
- Giữ nguyên Tác giả và 6 frame từng phần (`L1–L5`), đổi chỗ toàn bộ cặp kiểm `K1 ↔ K2` theo `ket-qua/schedule_r2.csv` để tránh lặp cặp Tác giả–K1 giữa hai vòng.
- Tổng số hộp sau K2 giảm nhẹ từ `476` (v1=v0) xuống `474` (do xóa 2 hộp `< 5` điểm bị `R_PTS` gắn cờ ở L1 và L5); đồng thời áp dụng **Đơn A** siết dung sai kích thước `±5%`/`±10%` trong `<= 30 m`.

## 3 kết luận có số liệu
1. **Giảm mạnh tổng lỗi qua hai vòng:** Tổng lỗi ghi nhận trong nhật ký giảm `78,2%`, từ **87 lỗi** (`audit_log_r1.csv`) xuống **19 lỗi** (`audit_log_r2.csv`), đồng thời lỗi `K1` gây thêm giảm từ **5 ca** (Vòng 1) xuống **0 ca** (Vòng 2).
2. **Hiệu quả Cổng QC & `ĐX-01`/`ĐX-02`:** Lỗi `E2` (sai đáy z) giảm từ **45 ca** xuống **4 ca** (`-91,1%`), và lỗi `E1` (sai hướng) giảm từ **22 ca** xuống **0 ca** (`-100%`) nhờ bước rà trục PCA + camera trước khi lưu.
3. **Điểm tồn đọng chuyển sang kiểm tay ở lượt 3:** Trong Vòng 2, `9/19` lỗi (`E2=4`, `E3=5`) được Cổng QC `checks.py` gắn cờ và K1 xử lý dứt điểm ở lượt 2 (`co_bi_script_co=co`); `10/19` ca còn lại là lỗi tâm `E7` (`5` ca) và `occluded` `E8` (`5` ca) không bị script cờ nên cần người kiểm K2 chốt ở lượt 3.
