# 練習問題 7-9 解答

## コード
```python
class Animal:
    def speak(self):
        print("......")

class Cat(Animal):
    def speak(self):
        print("ニャー")

class Dog(Animal):
    def speak(self):
        print("ワン")

cat = Cat()
cat.name = "タマ"
cat.age = 3

dog = Dog()
dog.name = "ポチ"
dog.age = 5

cat.speak()
dog.speak()
```