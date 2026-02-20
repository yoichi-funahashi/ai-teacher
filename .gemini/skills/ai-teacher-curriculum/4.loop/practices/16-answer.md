# 練習問題 4-16 解答

## コード
```python
num = int(input())

x = 2
while num > 1:
    if num % x == 0:
        print(x, end=" ")
        num //= x
    else:
        x += 1
print() # 改行
```