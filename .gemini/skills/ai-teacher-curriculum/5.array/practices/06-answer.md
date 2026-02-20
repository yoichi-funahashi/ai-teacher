# 練習問題 5-6 解答

## コード
```python
kuku = []

# 二次元リストの作成
for i in range(1, 10):
    row = []
    for j in range(1, 10):
        row.append(i * j)
    kuku.append(row)

# 表示
for row in kuku:
    for val in row:
        print(f"{val:2}", end=" ")
    print()
```