# 練習問題 6-6 解答

## コード
```python
def print_kuku_row(n):
    for i in range(1, 10):
        print(f"{n * i:2}", end=" ")
    print() # 改行

for i in range(1, 10):
    print_kuku_row(i)
```