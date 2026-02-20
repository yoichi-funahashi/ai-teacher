# 練習問題 7-4 解答

## コード
```python
class Dog:
    def set_name(self, name):
        self.name = name

    def set_age(self, age):
        self.age = age

    def set_breed(self, breed):
        self.breed = breed

    def show_profile(self):
        print(f"名前は、{self.name}です。年齢は、{self.age}歳です。犬種は、{self.breed}です。")

dog = Dog()
dog.set_name("次郎")
dog.set_age(7)
dog.set_breed("柴犬")
dog.show_profile()
```