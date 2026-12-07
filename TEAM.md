# LAB 21 · Nhóm

Tên nhóm: cá nhân (Trần Thị Nhài) · Lớp: L3B · Repo: K5-L3B-Track3-Day21-TranThiNhai-2A202603911-LoRASFT

| STT | Họ và tên | MSSV | Vai trò | Đã nộp link LMS |
|---|---|---|---|---|
| 1 | Trần Thị Nhài (trưởng nhóm) | 2A202603911 | Làm toàn bộ CP1–CP4 và bonus | có |

# Cá nhân

## TranThiNhai-2A202603911

- Checkpoint đã làm: CP1 / CP2 / CP3 / CP4 + bonus
- Đã làm gì: Chạy mask audit và viết nhận xét về phần được tính loss. Train adapter LoRA (r=16, all-linear, 1040 row) trên Kaggle T4, so sánh với base zero/few-shot trên 60 task dev với k = 3 kèm regression SQL. Export GGUF f16/Q8_0/Q4_K_M, chạy lại dev slice, rồi viết REPORT.
- Bonus: export với `--no-template-kwargs` (pass^k rơi còn 0.13–0.23 do template không khớp); train cả hai contract `--contracts tool sql` (SQL 0.20 → 0.80, tool 0.95) và giải thích regression lúc đó đo bằng gì; so sánh `q_proj,v_proj` r=70 với all-linear r=16 ở số tham số tương đương (0.90 so với 1.00 trên 20 task). Chi tiết ở REPORT §4 và §6.
- Đóng góp: 100%
