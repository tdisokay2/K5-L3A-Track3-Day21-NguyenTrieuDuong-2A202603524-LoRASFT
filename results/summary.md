# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.17 | 0.15 | 1.00 | 946 | 10435 | live |
| base-tool-few | tool | few | 0.37 | 0.35 | 1.00 | 1922 | 11080 | live |
| base-sql-few | sql | few | 0.32 | 0.15 | 0.73 | 471 | 1596 | live |
| adapted-tool-zero | tool | zero | 0.98 | 0.95 | 1.00 | 1037 | 3102 | live |
| adapted-sql-few | sql | few | 0.45 | 0.40 | 1.00 | 471 | 1135 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.35,
  "adapted": 0.95
 },
 "tokens_per_solved": {
  "base_best": 11080,
  "adapted": 3102
 },
 "regression": {
  "contract": "sql",
  "base": 0.15,
  "adapted": 0.4,
  "delta": 0.25
 }
}
```
