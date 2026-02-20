# 練習問題 7-1 解答

## コード
```python
class Dog:
    def set_name(self, name):
        self.name = name

    def show_profile(self):
        print(f"名前は、{self.name}です。")

dog = Dog()
dog.set_name("ポチ")
dog.show_profile()
```