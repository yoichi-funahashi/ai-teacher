# 練習問題 7-8 解答

## コード
```python
class Animal:
    def show_profile(self):
        print(f"名前は{self.name}、{self.age}歳です。")

class Cat(Animal):
    def sleep(self):
        print("スースー寝てます。")

cat = Cat()
cat.name = "タマ"
cat.age = 3

cat.show_profile()
cat.sleep()
```