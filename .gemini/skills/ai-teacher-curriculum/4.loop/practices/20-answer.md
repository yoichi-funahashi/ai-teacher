# 練習問題 4-20 解答

## コード
```python
size = int(input())
for i in range(1, size + 1):
    # 空白を (size - i) 個、* を i 個表示
    print(" " * (size - i) + "*" * i)
```