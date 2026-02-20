# 練習問題 5-4 解答

## コード
```python
numbers = []
for i in range(10):
    num = int(input())
    numbers.append(num)

total = sum(numbers)
avg = total / len(numbers)

print(f"合計: {total}")
print(f"平均: {avg}")
```