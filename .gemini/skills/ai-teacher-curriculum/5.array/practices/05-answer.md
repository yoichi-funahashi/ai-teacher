# 練習問題 5-5 解答

## コード
```python
num = int(input())
binary = []

while num > 0:
    remainder = num % 2
    binary.append(remainder)
    num //= 2

# 逆順に表示
for bit in reversed(binary):
    print(bit, end="")
print()
```