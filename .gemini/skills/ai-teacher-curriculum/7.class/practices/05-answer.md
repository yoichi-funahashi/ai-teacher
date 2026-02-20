# 練習問題 7-5 解答

## コード
```python
class Coin:
    def set_value(self, value):
        self.value = value
        self.count = 0  # 枚数は0で初期化

    def add_coins(self, count):
        self.count += count

    def get_count(self):
        return self.count

    def get_amount(self):
        return self.value * self.count

coin_500 = Coin()
coin_500.set_value(500)

coin_500.add_coins(3)

print(f"{coin_500.get_count()}枚")
print(f"{coin_500.get_amount()}円")
```