# Báo cáo điểm yếu v0 · Nhóm 40

Nguồn: `ket-qua/audit_log_r1.csv` (87 dòng lỗi xác minh sau lượt 3; tổng hợp từ `scripts/audit_report.py`).

## Bảng 1 · Mã lỗi × Tác giả (`nguon_loi = T`)

| Tác giả | Phần việc | Số hộp (`_T`) | E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 | Tổng lỗi `T` |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Trang | L1 | 88 | 1 | 4 | 0 | 0 | 0 | 3 | 0 | 0 | **8** |
| Ngan | L2 | 113 | 0 | 6 | 1 | 0 | 0 | 1 | 0 | 0 | **8** |
| Hanh | L3 | 74 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **1** |
| Hai | L4 | 101 | 1 | 4 | 1 | 0 | 0 | 3 | 0 | 0 | **9** |
| Tuan | L5 | 117 | 8 | 16 | 0 | 0 | 0 | 5 | 0 | 0 | **29** |
| **Tổng (`T`)** | **L1–L5** | **493** | **11** | **30** | **2** | **0** | **0** | **12** | **0** | **0** | **55** |

*(Ngoài 55 lỗi `nguon_loi=T`, nhật ký Vòng 1 còn ghi nhận 27 lỗi `PL` còn sót từ pre-label và 5 lỗi `K1` phát sinh trong lượt kiểm 1.)*

## Bảng 2 · Lỗi bị bỏ lọt & gây thêm × Người kiểm (`K1` ở lượt 2, `K2` bắt ở lượt 3)

| Người kiểm (`K1`) | Phần kiểm Vòng 1 | E1 bỏ lọt | E2 bỏ lọt | E6 bỏ lọt | Tổng bỏ lọt (`T`+`PL`) | Gây thêm (`nguon_loi=K1`) |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Ngan | L1 (88 hộp) | 0 | 1 | 1 | **2** | 1 (`E2`) |
| Hanh | L2 (113 hộp) | 1 | 2 | 1 | **4** | 1 (`E2`) |
| Hai | L3 (74 hộp) | 2 | 0 | 0 | **2** | 1 (`E2`) |
| Tuan | L4 (101 hộp) | 1 | 1 | 0 | **2** | 1 (`E2`) |
| Trang | L5 (117 hộp) | 1 | 1 | 5 | **7** | 1 (`E2`) |

## Mỗi người một điểm yếu, một hành động đo được (chốt trước Vòng 2)

| Thành viên | Điểm yếu (có số liệu Vòng 1) | Hành động đo được ở Vòng 2 | Chỉ số kiểm tra (cùng đơn vị Vòng 1 → Mục tiêu Vòng 2) |
| --- | --- | --- | --- |
| Trang | Lỗi tác giả phần L1 là `8/88` hộp (`0,91` lỗi/10 hộp), chủ yếu `E2` (4) và `E6` (3). | Chạy `checks.py` làm cổng QC trước khi lưu `_T` và kiểm đáy view Side cho mọi xe. | Lỗi `T`/10 hộp ở L1: **`0,91` → `0,40`** |
| Ngan | Lỗi `E2` khi làm tác giả phần L2 chiếm `6/8` lỗi (`0,53` lỗi E2/10 hộp). | Kiểm `|z_đáy - z_đất| <= 0,30 m` ở view Side trước khi bấm Save mỗi frame L2. | Lỗi `E2` của `T`/10 hộp ở L2: **`0,53` → `0,20`** |
| Hanh | Khi kiểm K1 ở L2 còn bỏ lọt `4/113` hộp (`0,35` lỗi bỏ lọt/10 hộp) và gây thêm 1 `E2`. | Dùng danh sách cờ `checks.py` rà từng hộp theo 4 góc nhìn và kiểm lại `z` đáy trước khi Save. | Lỗi K1 bỏ lọt/10 hộp kiểm: **`0,35` → `0,15`** |
| Hai | Lỗi tác giả phần L4 là `9/101` hộp (`0,89` lỗi/10 hộp: `E2=4`, `E6=3`, `E3=1`, `E1=1`). | Chạy `checks.py` kiểm `R_DAY`, `R_SIZE`, `R_GHOST_GROUND` và chỉnh kích thước theo Đơn A trước khi chuyền. | Lỗi `T`/10 hộp ở L4: **`0,89` → `0,40`** |
| Tuan | Lỗi `E2` khi làm tác giả phần L5 là `16/117` hộp (`1,37` lỗi E2/10 hộp) do nhiều hộp giữ nguyên đáy từ pre-label. | Hạ nguyên lòng hộp chạm hàng điểm mặt đường ở view Side cho 100% hộp và kiểm bằng `R_DAY` trước khi xuất `_T`. | Lỗi `E2` của `T`/10 hộp ở L5: **`1,37` → `0,40`** |

## Lỗi lặp lại cả nhóm → Đề xuất đổi quy tắc đã gửi

| Mã lỗi | Tổng số lần (`audit_log_r1.csv`) | Quy tắc liên quan | Mã đề xuất đổi quy tắc |
| --- | ---: | --- | --- |
| `E2` (Sai đáy z) | 45 | `R-N40-04` | `ĐX-01` |
| `E1` (Sai hướng) | 22 | `R-N40-03` | `ĐX-02` |
| `E6` (Hộp ma / trùng) | 17 | `R-N40-02` | `ĐX-03` |

## Lưu ý
Báo cáo này là phản hồi nghề nghiệp nhằm cải thiện quy trình ở Vòng 2, không dùng để xếp hạng thành viên.
