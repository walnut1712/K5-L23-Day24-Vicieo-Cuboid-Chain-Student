# Guideline v1 · Day 24 · Nhóm 40

- **Cơ sở áp dụng:** Cập nhật từ `guideline_v0.md` theo 3 đề xuất được duyệt (`ĐX-01`, `ĐX-02`, `ĐX-03`) và **Đơn đổi yêu cầu A** do Coach công bố lúc phút 145. Đề xuất `ĐX-04` (`cho_duyet`) **không** áp dụng ở Vòng 2; các ca mơ hồ liên quan đánh dấu `ambiguous_pending=yes` khi lấy mẫu QC 5.
- **Phạm vi & hệ trục:** 5 lớp cố định (`Car`, `Truck`, `Bus`, `Pedestrian`, `Cyclist`). Ở Vòng 2 theo **Đơn A**, phạm vi siết chính nằm trong bán kính ngang **`<= 30 m`** (vẫn giữ các hộp hiện có ở `30–50 m` để đảm bảo tính liên tục khi đối chiếu Gold tổng thể).

## Quy tắc đo được (v1)

- **`[R-N40-01]` Che khuất (`occluded`):** Gán `occluded=1` khi vật bị che `>= 15–20%` trên ảnh camera hoặc cụm điểm LiDAR đứt đoạn rõ; ngược lại `occluded=0`.
- **`[R-N40-02]` Thưa điểm & lọc hộp ma (cập nhật `ĐX-03`):** Gán khi vật có `>= 5` điểm LiDAR (hoặc thấy rõ trên camera). Bắt buộc xóa các hộp có `< 5` điểm hoặc chỉ gồm điểm mặt đất (`< 3` điểm cao hơn `ground + 0,25 m`) hoặc trùng `BEV-IoU > 0,30` qua cổng QC (`R_PTS`, `R_GHOST_GROUND`, `R_OVERLAP`).
- **`[R-N40-03]` Hướng đầu xe (`yaw`, cập nhật `ĐX-02`):** Đối chiếu ảnh camera (đèn pha trước / đèn hậu đỏ sau) và trục chính cụm điểm LiDAR ở view Top; độ lệch `<= 30°` (xóa sạch cảnh báo `R_HEADING_PCA`). Lệch `30°–90°` là `E1` (`chinh`); `> 90°` ngược đầu là `E1` (`nang`).
- **`[R-N40-04]` Đáy chạm đường (`z`, cập nhật `ĐX-01`):** Mọi hộp phải được kéo nguyên lòng hộp ở view Side chạm hàng điểm mặt đường gần nhất và kiểm bằng `R_DAY` trước khi lưu; sai số `|z_đáy - z_đất| <= 0,30 m`.
- **`[R-N40-05]` Ranh giới lớp:** Sedan/SUV/MPV → `Car`; bán tải thùng rời, xe tải nhẹ, van chở hàng → `Truck`; xe khách `>= 10 m` → `Bus`; người dắt xe hai bánh → `Pedestrian`; người ngồi lái xe hai bánh → `Cyclist`.
- **`[R-N40-06]` Kích thước & tâm (cập nhật `Đơn A`):** Trong bán kính **`<= 30 m`**, kích thước `(l, w, h)` phải nằm trong khoảng Bảng 4.3 với dung sai **`± 5%`** cho `Car`, `Truck`, `Bus` và **`± 10%`** cho `Pedestrian`, `Cyclist` (ngoài `30–50 m` giữ `± 15%`). Tâm hộp lệch cụm điểm `<= 0,30 m`.

## Changelog v0 → v1

| Phiên bản | Mã phê duyệt | Nội dung thay đổi |
| --- | --- | --- |
| `v1` | `ĐX-01` | Bắt buộc kiểm `R_DAY` trước khi lưu lượt T và K1 để xử lý lỗi `E2` lặp lại (45 ca Vòng 1). |
| `v1` | `ĐX-02` | Bổ sung bước căn trục PCA cụm điểm LiDAR kết hợp camera ở view Top cho các ca `E1` (22 ca Vòng 1). |
| `v1` | `ĐX-03` | Đưa `R_GHOST_GROUND`, `R_PTS`, `R_OVERLAP` làm cổng QC bắt buộc xóa hộp ma trước khi chuyền lượt. |
| `v1` | `Đơn A` | Siết phạm vi trọng tâm xuống `<= 30 m` với dung sai kích thước `±5%` (`Car/Truck/Bus`) và `±10%` (`Pedestrian/Cyclist`). |
