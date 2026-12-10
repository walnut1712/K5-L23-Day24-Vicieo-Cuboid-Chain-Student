# Session · Day 24

- **Mã nhóm:** 40
- **SEED:** `40` (random 30 frame từ 300 frame của `Data-VF` `sequence_01`–`sequence_05` bằng `random.Random(40)`)
- **SHA256 danh sách frame (`local/frames.txt`):** `977c9740c59c0fd67bb941a0313997da8bc886c8df72724e1dc41a9e49d269d0`
- **Thứ tự thành viên:** `Trang`, `Ngan`, `Hanh`, `Hai`, `Tuan`

## Bảng phần việc và lịch chuyền Vòng 1 (`ket-qua/schedule.csv`)

| Phần việc | 6 frames được giao | Tác giả (T) | K1 vòng 1 | K2 vòng 1 | Máy chứa task CVAT |
| --- | --- | --- | --- | --- | --- |
| L1 | `s04f54 s05f56 s05f28 s01f16 s03f05 s03f24` | Trang | Ngan | Hanh | MacBook (Trang) · Task ID: `47` |
| L2 | `s02f45 s02f05 s03f58 s03f21 s04f45 s01f14` | Ngan | Hanh | Hai | Windows (Ngan) · Task ID: `48` |
| L3 | `s05f30 s02f06 s01f30 s02f43 s04f55 s01f27` | Hanh | Hai | Tuan | Windows (Hanh) · Task ID: `49` |
| L4 | `s02f30 s03f40 s01f58 s03f08 s03f46 s02f14` | Hai | Tuan | Trang | MacBook (Hai) · Task ID: `50` |
| L5 | `s05f22 s05f27 s01f49 s04f28 s01f25 s03f41` | Tuan | Trang | Ngan | Windows (Tuan) · Task ID: `46` |

## Vai phụ trách cố định cả buổi

| Thành viên | Hệ điều hành | Vai phụ trách |
| --- | --- | --- |
| Trang | macOS (MacBook) | Guideline Owner (`guideline_v0.md`, `cr_form.csv`, `guideline_v1.md`) |
| Ngan | Windows | Audit Lead (`audit_log_r1.csv`, `audit_log_r2.csv`, `member_report_v0/v1.md`) |
| Hanh | Windows | QA Lead (`qc5.csv`, `qc5-frames.csv`, `decision.md` / `qc5.pdf`) |
| Hai | macOS (MacBook) | Script Lead (`checks.py`, `script_eval`, `bev_viz`, `script_report.md`) |
| Tuan | Windows | Ops & Submission Lead (`session.md`, `schedule*.csv`, `labkit`, `gold_report.md`, `present.pdf`) |

## Cập nhật Vòng 2 (`ket-qua/schedule_r2.csv`) & Đơn đổi yêu cầu

- **Đơn đổi yêu cầu áp dụng (16:25):** **Đơn A** — Siết phạm vi trọng tâm xuống `<= 30 m`, dung sai kích thước `±5%` (`Car, Truck, Bus`) và `±10%` (`Pedestrian, Cyclist`).
- **Thay đổi lịch chuyền Vòng 2 (`--round 2`):** Giữ nguyên Tác giả và 6 frame mỗi phần, đổi chỗ `K1 ↔ K2` (`L1`: Trang→Hanh→Ngan; `L2`: Ngan→Hai→Hanh; `L3`: Hanh→Tuan→Hai; `L4`: Hai→Trang→Tuan; `L5`: Tuan→Ngan→Trang).

