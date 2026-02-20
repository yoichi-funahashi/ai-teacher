# 練習問題 6-8 解答

## コード
```python
def draw_triangle(size, char='*'):
    for i in range(1, size + 1):
        print(char * i)

draw_triangle(3)      # 文字を省略（*になる）
draw_triangle(3, '$') # 文字を指定
```