# 練習問題 4-21 解答

## コード
```python
size = int(input())

for i in range(size):
    for j in range(size):
        if i == j or j == (size - 1 - i):
            print("*", end="")
        else:
            print(" ", end="")
    print()
```