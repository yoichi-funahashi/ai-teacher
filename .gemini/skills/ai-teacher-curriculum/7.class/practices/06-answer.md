# 練習問題 7-6 解答

## コード
```python
class Coin:
    def __init__(self, value):
        self.value = value
        self.count = 0

    def add_coins(self, count):
        self.count += count

    def get_count(self):
        return self.count

    def get_amount(self):
        return self.value * self.count

coin_100 = Coin(100)
coin_500 = Coin(500)

coin_100.add_coins(5)
coin_500.add_coins(2)

amount_100 = coin_100.get_amount()
amount_500 = coin_500.get_amount()

print(f"100円玉: {amount_100}円")
print(f"500円玉: {amount_500}円")
print(f"合計: {amount_100 + amount_500}円")
```