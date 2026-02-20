# 練習問題 6-5 解答

## コード
```python
def draw_triangle_char(size, char):
    for i in range(1, size + 1):
        print(char * i)

s = int(input())
c = input()
draw_triangle_char(s, c)
```