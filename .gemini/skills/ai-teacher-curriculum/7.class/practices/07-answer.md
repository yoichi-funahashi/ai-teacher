# 練習問題 7-7 解答

## コード
```python
class Animal:
    def show_profile(self):
        print(f"名前は{self.name}、{self.age}歳です。")

# Animalを継承したCatクラス
class Cat(Animal):
    pass

cat = Cat()
cat.name = "タマ"
cat.age = 3

cat.show_profile()
```