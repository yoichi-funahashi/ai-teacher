# 練習問題 4-15 解答

## コード
```python
num = int(input())
is_prime = True

for i in range(2, num):
    if num % i == 0:
        is_prime = False
        break

if num > 1 and is_prime:
    print(f"{num}は素数です")
else:
    print(f"{num}は素数ではありません")
```