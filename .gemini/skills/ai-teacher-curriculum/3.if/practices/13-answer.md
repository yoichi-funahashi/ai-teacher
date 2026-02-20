# 練習問題 3-13 解答

## コード
```python
month = int(input())

if month == 2:
    year = int(input())
    # うるう年の判定
    if year % 400 == 0:
        print("29日")
    elif year % 100 == 0:
        print("28日")
    elif year % 4 == 0:
        print("29日")
    else:
        print("28日")
elif month in [4, 6, 9, 11]:
    print("30日")
else:
    print("31日")
```