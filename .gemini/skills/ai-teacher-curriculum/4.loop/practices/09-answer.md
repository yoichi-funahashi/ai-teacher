# 練習問題 4-9 解答

## コード
```python
# 最初の値を基準にするため、ループの外で1回入力を受け取る方法もありますが、
# ここでは十分に大きな数と小さな数で初期化するか、リストを使う方法が簡単です。
# 今回はリストを使わずに実装する例を示します。

num = int(input())
max_val = num
min_val = num

for i in range(9):
    num = int(input())
    if num > max_val: max_val = num
    if num < min_val: min_val = num

print(f"最大値: {max_val}\n最小値: {min_val}")
```