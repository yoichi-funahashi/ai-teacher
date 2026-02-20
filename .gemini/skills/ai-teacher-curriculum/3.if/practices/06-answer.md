# 練習問題 3-6 解答

## コード
```python
num = int(input())

if num > 0:
    if num % 2 == 0:
        print("正の偶数")
    else:
        print("正の奇数")
elif num < 0:
    if num % 2 == 0:
        print("負の偶数")
    else:
        print("負の奇数")
```