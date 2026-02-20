# 練習問題 5-7 解答

## コード
```python
# 九九テーブル作成
kuku = []
for i in range(1, 10):
    row = []
    for j in range(1, 10):
        row.append(i * j)
    kuku.append(row)

x = int(input())
y = int(input())

# 入力値に対応する値をリストから取得
# (x段目はインデックス x-1)
print(kuku[x-1][y-1])
```