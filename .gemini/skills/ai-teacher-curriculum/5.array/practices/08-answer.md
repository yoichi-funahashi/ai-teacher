# 練習問題 5-8 解答

## コード
```python
numbers = []
for i in range(10):
    num = int(input())
    numbers.append(num)

numbers.sort()

for num in numbers:
    print(num)
```