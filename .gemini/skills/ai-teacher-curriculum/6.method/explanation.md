# Pythonでの関数（メソッド）

### 1. 関数の定義
`def` キーワードを使って関数を定義します。関数を使うことで、特定の処理をひとまとめにして再利用できます。

```python
def say_hello():
    print("Hello, World!")

# 関数の呼び出し
say_hello()
```

### 2. 引数と戻り値
関数に値を渡すための「引数（ひきすう）」と、処理結果を返す「戻り値（もどりち）」を設定できます。

```python
def add(a, b):
    return a + b

result = add(3, 5)
print(f"結果: {result}")
```