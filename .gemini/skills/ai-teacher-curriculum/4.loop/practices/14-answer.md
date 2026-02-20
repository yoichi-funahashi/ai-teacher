# 練習問題 4-14 解答

## コード
```python
strikes = 0
balls = 0

while strikes < 3 and balls < 4:
    print(f"ストライク={strikes}, ボール={balls}")
    print("1:ストライク, 2:ボール, 3:ファウル ?")
    kind = int(input())

    if kind == 1: # ストライク
        strikes += 1
    elif kind == 2: # ボール
        balls += 1
    elif kind == 3: # ファウル
        if strikes < 2:
            strikes += 1

if strikes == 3:
    print("アウト！")
else:
    print("フォアボール！")
```