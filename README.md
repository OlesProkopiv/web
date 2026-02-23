
## 1. Породжувальний шаблон: Factory Method (Фабричний метод)

**Проблема, яку вирішує:**
Коли клас не знає заздалегідь, об'єкти яких підкласів йому потрібно створювати. Це дозволяє уникнути жорсткої прив'язки коду до конкретних класів об'єктів.

**Ідея реалізації:**
Створення інтерфейсу для створення об'єктів, але делегування рішення про те, який саме клас інстанціювати, підкласам. 

**UML-діаграма:**
```mermaid
classDiagram
    class Car {
        <<interface>>
        +get_specs()
    }
    class AudiRS {
        +get_specs()
    }
    class VolvoCX {
        +get_specs()
    }
    class CarFactory {
        +create_car(car_type) Car
    }
    
    Car <|.. AudiRS : Реалізує
    Car <|.. VolvoCX : Реалізує
    CarFactory ..> Car : Створює
```
**Реалізація коду:**
```python
class Car:
    def get_specs(self):
        pass

class AudiRS(Car):
    def get_specs(self):
        return "Audi RS 2011"

class VolvoCX(Car):
    def get_specs(self):
        return "Volvo CX 2019"

class CarFactory:
    def create_car(self, car_type):
        if car_type == "audi":
            return AudiRS()
        elif car_type == "volvo":
            return VolvoCX()
        raise ValueError("Unknown car type")

factory = CarFactory()
my_car1 = factory.create_car("audi")
my_car2 = factory.create_car("volvo")
print(my_car1.get_specs())
print(my_car2.get_specs())


```

Доцільність застосування:
У системах управління автопарком, каталогах автомобілів або іграх, де потрібно динамічно створювати різні типи об'єктів на основі вхідних даних чи конфігурації.

## 2. Структурний шаблон: Decorator (Декоратор)

**Проблема, яку вирішує:**
Необхідність динамічно додавати нову поведінку об'єктам без зміни їхнього базового коду та без створення величезної кількості підкласів для кожної можливої комбінації.

**Ідея реалізації:**
Помістити цільовий об'єкт в об'єкт-обгортку (декоратор), який має такий самий інтерфейс. Декоратор виконує свою додаткову функцію до або після виклику методу оригінального об'єкта.

**UML-діаграма:**
```mermaid
classDiagram
    class Laptop {
        <<interface>>
        +get_description()
        +get_price()
    }
    class HPLaptop {
        +get_description()
        +get_price()
    }
    class LaptopDecorator {
        -laptop: Laptop
        +get_description()
        +get_price()
    }
    class BacklitKeyboardDecorator {
        +get_description()
        +get_price()
    }
    class PremiumScreenDecorator {
        +get_description()
        +get_price()
    }
    
    Laptop <|.. HPLaptop : Реалізує
    Laptop <|.. LaptopDecorator : Реалізує
    LaptopDecorator o-- Laptop : Містить (Агрегація)
    LaptopDecorator <|-- BacklitKeyboardDecorator : Наслідує
    LaptopDecorator <|-- PremiumScreenDecorator : Наслідує
```
**Реалізація коду:**
```python
class Laptop:
    def get_description(self):
        pass

    def get_price(self):
        pass

class HPLaptop(Laptop):
    def get_description(self):
        return "HP Laptop"

    def get_price(self):
        return 500

class LaptopDecorator(Laptop):
    def __init__(self, laptop: Laptop):
        self._laptop = laptop

    def get_description(self):
        return self._laptop.get_description()

    def get_price(self):
        return self._laptop.get_price()

class BacklitKeyboardDecorator(LaptopDecorator):
    def get_description(self):
        return f"{self._laptop.get_description()} + Backlit Keyboard"

    def get_price(self):
        return self._laptop.get_price() + 50

class PremiumScreenDecorator(LaptopDecorator):
    def get_description(self):
        return f"{self._laptop.get_description()} + 16-inch Premium Screen"

    def get_price(self):
        return self._laptop.get_price() + 100

base_laptop = HPLaptop()
laptop_with_keyboard = BacklitKeyboardDecorator(base_laptop)
fully_loaded_laptop = PremiumScreenDecorator(laptop_with_keyboard)

print(fully_loaded_laptop.get_description())
print(fully_loaded_laptop.get_price())
```
Доцільність застосування:
В інтернет-магазинах або конфігураторах техніки, де користувач може обирати базову модель пристрою та додавати до неї різні опції.

## 3. Поведінковий шаблон: Strategy (Стратегія)

**Проблема, яку вирішує:**
Наявність кількох схожих алгоритмів, які потрібно часто перемикати під час виконання програми. Якщо реалізовувати їх через великий `if/else`, код стає важким для підтримки.

**Ідея реалізації:**
Виділення сімейства алгоритмів в окремі класи (стратегії), які мають спільний інтерфейс. Головний контекстний об'єкт зберігає посилання на стратегію і делегує їй виконання завдання.

**UML-діаграма:**
```mermaid
classDiagram
    class PricingStrategy {
        <<interface>>
        +calculate_price(base_price, battery_capacity)
    }
    class MarketPriceStrategy {
        +calculate_price(base_price, battery_capacity)
    }
    class QuickSaleStrategy {
        +calculate_price(base_price, battery_capacity)
    }
    class TradeInStrategy {
        +calculate_price(base_price, battery_capacity)
    }
    class PhoneSale {
        -model: str
        -storage: int
        -battery_capacity: int
        -base_price: int
        -strategy: PricingStrategy
        +set_strategy(strategy: PricingStrategy)
        +get_final_price()
    }
    
    PricingStrategy <|.. MarketPriceStrategy : Реалізує
    PricingStrategy <|.. QuickSaleStrategy : Реалізує
    PricingStrategy <|.. TradeInStrategy : Реалізує
    PhoneSale o-- PricingStrategy : Використовує (Агрегація)
```
**Реалізація коду:**
```python
class PricingStrategy:
    def calculate_price(self, base_price, battery_capacity):
        pass

class MarketPriceStrategy(PricingStrategy):
    def calculate_price(self, base_price, battery_capacity):
        penalty = (100 - battery_capacity) * 1.5
        return base_price - penalty

class QuickSaleStrategy(PricingStrategy):
    def calculate_price(self, base_price, battery_capacity):
        penalty = (100 - battery_capacity) * 2
        return base_price - penalty - 50

class TradeInStrategy(PricingStrategy):
    def calculate_price(self, base_price, battery_capacity):
        return base_price * 0.7

class PhoneSale:
    def __init__(self, model, storage, battery_capacity, strategy: PricingStrategy):
        self.model = model
        self.storage = storage
        self.battery_capacity = battery_capacity
        self.base_price = 400 if storage == 128 else 500
        self.strategy = strategy

    def set_strategy(self, strategy: PricingStrategy):
        self.strategy = strategy

    def get_final_price(self):
        return self.strategy.calculate_price(self.base_price, self.battery_capacity)

my_phone = PhoneSale("iPhone 12", 128, 83, MarketPriceStrategy())
print(my_phone.get_final_price())

my_phone.set_strategy(QuickSaleStrategy())
print(my_phone.get_final_price())

my_phone.set_strategy(TradeInStrategy())
print(my_phone.get_final_price())
```
Доцільність застосування:
У системах оцінки вартості товарів, де кінцева ціна залежить від обраного алгоритму продажу (наприклад, звичайний продаж, швидкий продаж або Trade-In).
