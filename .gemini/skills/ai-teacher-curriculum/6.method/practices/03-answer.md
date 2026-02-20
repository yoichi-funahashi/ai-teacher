# 練習問題 6-3 解答

## コード
```python
def max_value(a, b):
    if a > b:
        return a
    else:
        return b

x = int(input())
y = int(input())
result = max_value(x, y)
print(result)
```