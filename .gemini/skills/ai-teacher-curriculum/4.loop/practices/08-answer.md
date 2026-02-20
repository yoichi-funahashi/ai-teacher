# 練習問題 4-8 解答

## コード
```python
max_val = 0

for i in range(10):
    num = int(input())
    if num > max_val:
        max_val = num

print(f"最大値: {max_val}")
```