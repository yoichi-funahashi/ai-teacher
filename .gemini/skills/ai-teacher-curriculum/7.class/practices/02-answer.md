# 練習問題 7-2 解答

## コード
```python
class Dog:
    def set_name(self, name):
        self.name = name

    def set_age(self, age):
        self.age = age

    def show_profile(self):
        print(f"名前は、{self.name}です。年齢は、{self.age}歳です。")

dog = Dog()
dog.set_name("ポチ")
dog.set_age(3)
dog.show_profile()
```