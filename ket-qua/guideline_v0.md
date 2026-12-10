# Guideline v0 · Day 24 · Nhóm 40

- **Phạm vi & hệ trục:** 5 lớp cố định (`Car`, `Truck`, `Bus`, `Pedestrian`, `Cyclist`) trong bán kính ngang `<= 50 m` theo tâm hộp. Hệ trục VF: `+x` trái, `+y` sau, `+z` lên; `yaw` tính từ `+x` ngược chiều kim đồng hồ (rad). Gán cuboid chế độ **Shape** cho từng frame (không dùng Track).

## Quy tắc đo được (v0)

- **`[R-N40-01]` Che khuất (`occluded`):** Gán `occluded=1` khi vật bị che `>= 15–20%` trên ảnh camera hoặc cụm điểm LiDAR đứt đoạn rõ; ngược lại `occluded=0`.
- **`[R-N40-02]` Thưa điểm & phạm vi:** Gán khi vật trong `<= 50 m` có `>= 5` điểm LiDAR (hoặc thấy rõ trên camera); `< 5` điểm và mờ trên camera thì không gán. Hộp không có vật thật là hộp ma (`E6`).
- **`[R-N40-03]` Hướng đầu xe (`yaw`):** Đối chiếu ảnh camera (đèn pha trước / đèn hậu đỏ sau); độ lệch `<= 30°`. Xe đỗ vẫn giữ hướng theo đầu xe. Lệch `30°–90°` là `E1` (chính); `> 90°` ngược đầu là `E1` (nặng).
- **`[R-N40-04]` Đáy chạm đường (`z`):** Hạ nguyên lòng hộp ở view Side chạm hàng điểm mặt đường xung quanh; sai số `|z_đáy - z_đất| <= 0,30 m`. Vượt `0,30 m` là `E2` (chính).
- **`[R-N40-05]` Ranh giới lớp:** Sedan/SUV/MPV → `Car`; bán tải thùng rời, xe tải nhẹ, van chở hàng → `Truck`; xe khách dài `>= 10 m` → `Bus`; người dắt xe hai bánh (chân chạm đất) → `Pedestrian`; người ngồi lái xe hai bánh → `Cyclist`.
- **`[R-N40-06]` Kích thước & tâm:** `(l, w, h)` nằm trong khoảng Bảng 4.3 `± 15%` (vượt `15%` → `E3`); tâm hộp khớp cụm điểm ở Top/Front, lệch tâm `<= 0,30 m` và `BEV-IoU >= 0,70` (lệch rõ `> 0,30 m` → `E7`).

## Bảng mã lỗi chuẩn (`E1`–`E8`)

| Mã | Tên lỗi | Tiêu chí nhận ra | Mức mặc định |
| --- | --- | --- | --- |
| `E1` | Sai hướng | Yaw lệch `> 90°` (ngược đầu: `nang`), hoặc lệch `30°–90°` (`chinh`) | `nang` / `chinh` |
| `E2` | Sai đáy z | Đáy hộp lơ lửng hoặc chìm `> 0,30 m` so với mặt đường | `chinh` |
| `E3` | Sai kích thước | Dài/rộng/cao lệch `> 15%` so với vật hoặc ngoài Bảng 4.3 `± 15%` | `chinh` |
| `E4` | Sai lớp | Nhầm `Car/Truck`, `Bus/Truck`, `Pedestrian/Cyclist` (`Ped ↔ Cyc` là `nang`) | `nang` / `chinh` |
| `E5` | Thiếu vật | Vật đủ điều kiện trong `<= 50 m` chưa có hộp (`<= 30 m`: `nang`; `30–50 m`: `chinh`) | `nang` / `chinh` |
| `E6` | Hộp ma / trùng | Hộp `< 5` điểm trùng nền/tường/cây hoặc chồng `BEV-IoU > 0,30` | `chinh` |
| `E7` | Lệch tâm | Tâm lệch rõ `> 0,30 m` (so gold: cặp ghép có `BEV-IoU` trong `[0,50; 0,70)`) | `chinh` |
| `E8` | Sai `occluded` | Bật/tắt `occluded` sai so với ngưỡng che khuất `15–20%` | `nhe` |
