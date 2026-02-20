# Pythonでのクラスとオブジェクト指向

### 1. クラスの定義とインスタンス化
クラスはオブジェクトの設計図です。`class` キーワードで定義し、`__init__` メソッド（コンストラクタ）で初期化を行います。

```python
class Dog:
    def __init__(self, name, age):
        self.name = name  # インスタンス変数
        self.age = age

    def bark(self):
        print(f"{self.name}がワンと鳴きました。")

# インスタンス化（オブジェクトの生成）
my_dog = Dog("ポチ", 3)
my_dog.bark()
print(f"年齢: {my_dog.age}")
```

### 2. 継承
既存のクラス（親クラス）の機能を引継ぎ、新しいクラス（子クラス）を作成することを「継承」と呼びます。

```python
class Animal:
    def eat(self):
        print("食事をします")

# Animalクラスを継承したCatクラス
class Cat(Animal):
    def meow(self):
        print("ニャー")

my_cat = Cat()
my_cat.eat()   # 親クラスのメソッドが使える
my_cat.meow()  # 自身のメソッド
```

### 3. selfについて
メソッドの第一引数にある `self` は、そのメソッドを呼び出しているインスタンス自身を指します。クラス内で変数やメソッドにアクセスする際に必要です。