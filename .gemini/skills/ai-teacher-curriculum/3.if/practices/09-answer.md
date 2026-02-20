# 練習問題 3-9 解答

## コード
```python
day = int(input())  # 曜日
time = int(input()) # 時間帯

# 日曜(0)は常に休診、夜間(2)も常に休診
if day == 0 or time == 2:
    print("休診")
# 土曜(6)の午後(1)は休診
elif day == 6 and time == 1:
    print("休診")
# それ以外は診療
else:
    print("診療")
```