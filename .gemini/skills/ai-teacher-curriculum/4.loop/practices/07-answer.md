# 練習問題 4-7 解答

## コード
```python
giants_total = 0
tigers_total = 0

for i in range(1, 10):
    print(f"{i}回表、巨人の得点は？")
    giants_total += int(input())
    print(f"{i}回裏、阪神の得点は？")
    tigers_total += int(input())

print(f"巨人: {giants_total}点, 阪神: {tigers_total}点")
```