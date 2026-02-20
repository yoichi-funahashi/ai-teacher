# 練習問題 3-8 解答

## コード
```python
mid = int(input())
final = int(input())

if (mid >= 60 and final >= 60) or (mid + final >= 130) or (mid >= 90 or final >= 90):
    print("合格")
else:
    print("不合格")
```