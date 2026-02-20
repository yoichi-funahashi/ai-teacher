# 練習問題 6-7 解答

## コード
```python
def is_prime(n):
    if n < 2:
        return False
    for i in range(2, n):
        if n % i == 0:
            return False
    return True

# 10000から10099までチェック
for i in range(10000, 10100):
    if is_prime(i):
        print(i)
```