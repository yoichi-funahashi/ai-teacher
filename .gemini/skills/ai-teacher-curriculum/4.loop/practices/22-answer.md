# 練習問題 4-22 解答

## コード
```python
a = 0
b = 1

while a <= 1000:
    print(a, end=",")
    a, b = b, a + b
```