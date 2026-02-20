# 練習問題 5-2 解答

## コード
```python
numbers = []
for i in range(10):
    num = int(input())
    numbers.append(num)

# reversed()関数を使うと逆順に取り出せます
for num in reversed(numbers):
    print(num)
```