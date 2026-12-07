# LAB 21 · Báo cáo (1 trang)

Nhóm: Trần Thị Nhài (cá nhân) · Máy: Kaggle Tesla T4 (fp16 khi train, fp32 khi đánh giá) · Adapter: live do tôi tự train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-TranThiNhai-2A202603911-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://huggingface.co/chanhochust/lab21-qwen3-0.6b-n21-lora (thư mục `adapter/` + `n21-f16.gguf`, `n21-Q8_0.gguf`, `n21-Q4_K_M.gguf`) · Công cụ AI đã dùng: Claude Code (đọc tài liệu lab, sửa batch đánh giá trong notebook Kaggle, soạn nháp báo cáo từ số liệu trong `results/`)

## 1 · Mask audit
Ở mode `decision` chỉ 37/1194 token (3.1%) mang loss: đúng một `<tool_call>…</tool_call><|im_end|>` của quyết định cuối. System prompt, câu hỏi, các lượt gọi tool trước và mọi `<tool_response>` chỉ là ngữ cảnh; tool result bị loại vì đó là lời của database, train lên nó là dạy model tự bịa observation. Mode `everything` đẩy lên 1194/1194 token, kể cả tool result. Render cả trajectory một lần chỉ 1/4 lượt có prompt là prefix (Qwen3 bỏ `<think>` ở lượt cũ), nên mỗi quyết định là một row.

## 2 · Train
Config: LoRA r=16, α=32, dropout 0.05, target all-linear, lr 2e-4 (cosine, warmup 10), 1 epoch, effective batch 8, seed 21, fp16 · rows: 1040 (1058 trajectory → 782 PASS → 727 sau khử trùng → 1040 quyết định; 3.08% token mang loss; 10,092,544 tham số train = 1.67%) · thời gian: 11.4 phút (130 bước).
Loss giảm từ 0.65 (bước 5) xuống khoảng 0.002 từ bước 60, nhưng loss đo trên chính dữ liệu train và chỉ trên 3% token nên không cho biết model có làm đúng task chưa thấy hay không; vì vậy tôi không chọn hay đánh giá adapter theo loss mà theo pass^k trên 60 task dev ở bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 task dev mỗi contract, temperature 0.7, mọi run nhãn `live`.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (4 ví dụ) | 0.27 | 13283 |
| adapted | zero | 0.98 | 3401 |
| regression: contract còn lại (SQL) | base → adapted | 0.17 → 0.20 | 1816 → 1765 |

(base zero-shot: pass^k 0.07, 16631 tokens / solved.)

Kết luận: trên contract tool, adapter ở prompt zero thắng rõ prompt mạnh nhất của base (0.98 so với 0.27, chỉ 1/60 task là A-0212 không đạt đủ 3/3 lượt), và rẻ hơn khoảng 3.9 lần token cho mỗi task giải được vì prompt ngắn hơn (1055 so với 1920 token/call) và gần như không có lượt hỏng. Lỗi chính của base few-shot là không thực hiện hành động (không gán xe, không huỷ, không mở ticket) hoặc trả lời mà không gọi `get_shipment`. Trên SQL (không train) không thấy suy giảm: pass^k +0.03 (tương đương 2 task, trong mức nhiễu); format SQL tăng từ 0.68 lên 0.90 nhưng phần lớn lỗi còn lại là kết quả truy vấn sai, nên adapter không làm SQL tốt lên thực chất. Cái giá phải trả: model chỉ làm tốt đúng 6 họ task và 5 luật đã thấy khi train.

## 4 · Export
30 task dev đầu tiên, k = 3, llama-server `--jinja`, có gửi `enable_thinking=false`.

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 0.97 |
| n21-Q8_0.gguf | 639.4 | 0.97 |
| n21-Q4_K_M.gguf | 396.7 | 0.90 |

Export gần như giữ nguyên chất lượng: f16 và Q8_0 mất 1/30 task, Q4_K_M mất 3/30 task (format vẫn 1.00), nên Q8_0 là lựa chọn tốt nhất về kích thước và độ chính xác. Chat template có nằm trong GGUF (4168 ký tự). Thí nghiệm thêm `--no-template-kwargs` (`results/bonus-no-template/`): khi không gửi `enable_thinking=false`, pass^k rơi xuống 0.13 / 0.20 / 0.23 (f16 / Q8_0 / Q4_K_M) và format còn 0.84–0.89. Mức rơi xảy ra cả ở f16 nên nguyên nhân là template chứ không phải lượng tử hoá: prompt lúc serve không còn khớp với text lúc train (lúc train luôn có khối `<think></think>` rỗng).

## 5 · Điều chúng tôi chưa chắc
- Chỉ một seed train (21) và một lần đánh giá; 60 task × k = 3 nên mỗi task lệch 0.017 pass^k, chênh lệch SQL +0.03 và khác biệt giữa các file GGUF (1–3 task trên 30) có thể chỉ là nhiễu.
- Export chỉ chạy 30/60 task dev; mốc so sánh "trước export" (1.00) là kết quả HF trên cùng 30 task đó.
- Task dev được sinh từ cùng generator, cùng 6 họ task và cùng mẫu câu với train (chỉ khác `task_id` và lô hàng), nên 0.98 đo khả năng làm đúng phân phối này, chưa đo câu hỏi kiểu khác hay luật mới.
- Base được thử zero và few (4 ví dụ); chưa thử many-shot (`--many`), nên baseline có thể còn mạnh hơn một chút.
- Train trên T4 bằng fp16, đánh giá HF bằng fp32, còn GGUF chạy trên llama.cpp: khác backend và cách đếm token nên số token/call giữa HF (1055) và GGUF (1032) không so trực tiếp được.
- Không làm micro-sweep r × lr nên không biết config mặc định có tối ưu hay không.
- Hai thí nghiệm bonus ở §6 chỉ chạy 20 task dev mỗi contract, một seed: mỗi task lệch 0.05 pass^k, nên chênh lệch 1–2 task giữa các adapter chỉ là gợi ý.

## 6 · Bonus
Đã làm ba thí nghiệm thêm: `--no-template-kwargs` (kết quả ở §4, `results/bonus-no-template/`), train cả hai contract (`results/bonus-both-contracts/`), và `q_proj,v_proj` với số tham số tương đương (`results/bonus-qv-r70/`). Hai thí nghiệm sau chạy bước 3 với `--limit 20`, k = 3, nhãn `live`; base được chạy lại trên cùng 20 task ID. Số của adapter chính trên 20 task này được tính từ `per_task` trong `results/adapted-tool-zero.json` (20 task bonus là 20 task đầu của dev chính; base few-shot ra 0.35 ở cả hai lượt chạy).

| adapter (20 task dev / contract) | target · r · α | tham số train | rows | train | tool pass^k | SQL pass^k (format) |
|---|---|---|---|---|---|---|
| base, prompt tốt nhất (few) | — | — | — | — | 0.35 | 0.20 (0.63) |
| chính: chỉ tool | all-linear · 16 · 32 | 10,092,544 | 1040 | 11.4 phút | 1.00 | 0.20 |
| bonus: tool + sql | all-linear · 16 · 32 | 10,092,544 | 1407 | 13.9 phút | 0.95 | 0.80 (1.00) |
| bonus: chỉ tool, attention | q_proj,v_proj · 70 · 140 | 10,035,200 | 1040 | 9.0 phút | 0.90 | 0.25 (1.00) |

**Train cả hai contract.** SQL tăng từ 0.20 lên 0.80 (tokens / solved 1682 → 610), tool giữ ở 0.95. Trường `regression` trong `compare.json` của thí nghiệm này ghi delta +0.60, nhưng đó không còn là regression: SQL đã được train nên con số này đo mức học trên chính phân phối train. Khi train cả hai contract, LogiX không còn contract nào chưa train, nên regression phải đo bằng thứ khác: (a) so contract tool giữa adapter chỉ-tool và adapter tool + sql để xem hai task có cản nhau không: 1.00 → 0.95, tức 1/20 task, trong mức nhiễu; (b) một benchmark ngoài phân phối (kiến thức chung, hội thoại thường) để xem model có quên năng lực gốc không. Tôi đã đo (a), chưa đo (b).

**q_proj,v_proj so với all-linear.** Để số tham số tương đương, mỗi đơn vị rank trên q và v cho (1024 + 2048 + 1024 + 1024) × 28 = 143,360 tham số, nên r = 70 cho 10,035,200 tham số (all-linear r = 16 là 10,092,544); α = 140 để giữ α/r = 2. Với cùng ngân sách, LoRA chỉ trên attention kém hơn: 0.90 so với 1.00 trên tool; lỗi là thiếu bước nhắn khách (3 lượt) và một lần `assign_vehicle` trước `get_shipment` (vi phạm luật 1). Kết quả cùng hướng với "LoRA Without Regret" (đặt LoRA cả ở MLP tốt hơn chỉ ở attention khi cùng số tham số), nhưng chênh lệch chỉ 2/20 task với một seed nên tôi coi đây là gợi ý, không phải kết luận.
