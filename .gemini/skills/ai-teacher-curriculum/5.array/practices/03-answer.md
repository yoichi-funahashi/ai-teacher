# 練習問題 5-3 解答

## コード
```python
evens = []
odds = []

for i in range(10):
    num = int(input())
    if num % 2 == 0:
        evens.append(num)
    else:
        odds.append(num)

print(f"偶数: {evens}")
print(f"奇数: {odds}")
```