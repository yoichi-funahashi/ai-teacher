# 練習問題 7-3 解答

## コード
```python
class Dog:
    def set_name(self, name):
        self.name = name

    def set_age(self, age):
        self.age = age

    def show_profile(self):
        print(f"名前は、{self.name}です。年齢は、{self.age}歳です。")

dog1 = Dog()
dog1.set_name("ポチ")
dog1.set_age(3)

dog2 = Dog()
dog2.set_name("ハチ")
dog2.set_age(5)

dog1.show_profile()
dog2.show_profile()
```