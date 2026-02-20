# 練習問題 7-10 解答

## コード
```python
class Animal:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def show_profile(self):
        print(f"名前は{self.name}、{self.age}歳です。")

    def speak(self):
        print("......")

class Cat(Animal):
    def speak(self):
        print("ニャー")

class Dog(Animal):
    def speak(self):
        print("ワン")

# コンストラクタで初期化（Cat, DogはAnimalの__init__をそのまま継承して使うことも可能ですが、明示的に書く場合はsuperを使います）
cat = Cat("タマ", 3)
dog = Dog("ポチ", 5)

cat.show_profile()
cat.speak()

dog.show_profile()
dog.speak()
```