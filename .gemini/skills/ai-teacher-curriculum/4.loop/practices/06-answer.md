# 練習問題 4-6 解答

## コード
```python
wins = 0
losses = 0

for i in range(10):
    result = int(input())
    if result == 1:
        wins += 1
    elif result == 0:
        losses += 1

print(f"勝ち: {wins}回, 負け: {losses}回")
```