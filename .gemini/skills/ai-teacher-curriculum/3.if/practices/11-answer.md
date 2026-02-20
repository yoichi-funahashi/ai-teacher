# 練習問題 3-11 解答

## コード
```python
month = int(input())

if month == 2:
    print("28日")
elif month in [4, 6, 9, 11]:
    print("30日")
else:
    print("31日")
```