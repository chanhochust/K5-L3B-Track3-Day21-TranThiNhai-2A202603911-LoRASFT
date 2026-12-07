# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.18 | 0.15 | 1.00 | 946 | 9573 | live |
| base-tool-few | tool | few | 0.37 | 0.35 | 1.00 | 1920 | 11072 | live |
| base-sql-few | sql | few | 0.30 | 0.20 | 0.63 | 471 | 1682 | live |
| adapted-tool-zero | tool | zero | 0.93 | 0.90 | 1.00 | 1037 | 3270 | live |
| adapted-sql-few | sql | few | 0.35 | 0.25 | 1.00 | 471 | 1459 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.35,
  "adapted": 0.9
 },
 "tokens_per_solved": {
  "base_best": 11072,
  "adapted": 3270
 },
 "regression": {
  "contract": "sql",
  "base": 0.2,
  "adapted": 0.25,
  "delta": 0.05
 }
}
```
