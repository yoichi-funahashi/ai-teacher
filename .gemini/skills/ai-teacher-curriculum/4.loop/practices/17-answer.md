# 練習問題 4-17 解答

## コード
```python
for i in range(1, 10):
    for j in range(1, 10):
        print(f"{i * j:2}", end=" ") # 2桁で幅を揃えて表示
    print() # 行の終わりで改行
```