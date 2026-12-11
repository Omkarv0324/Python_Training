# 13 · Classes & OOP — Solutions

## Part 1
```python
# Core
class Dog:
    def __init__(self, name):
        self.name = name
    def bark(self):
        print("Woof")
Dog("Rex").bark()

# Stretch
class Dog:
    def __init__(self, name):
        self.name = name
    def __str__(self):
        return f"Dog named {self.name}"
print(Dog("Rex"))
```

## Part 2
```python
# Core + Stretch + Bonus combined
class Temperature:
    unit = "metric"                      # class attribute

    def __init__(self, celsius):
        self.celsius = celsius           # goes through the setter below

    @property
    def celsius(self):
        return self._celsius

    @celsius.setter
    def celsius(self, value):            # Bonus: validation
        if value < -273.15:
            raise ValueError("below absolute zero")
        self._celsius = value

    @property
    def fahrenheit(self):                # Core
        return self._celsius * 9 / 5 + 32

    @classmethod
    def from_fahrenheit(cls, f):         # Stretch
        return cls((f - 32) * 5 / 9)


t = Temperature(25)
print(t.fahrenheit)                      # 77.0
print(Temperature.from_fahrenheit(212).celsius)   # 100.0
```

## Part 3
```python
# Core
class Shape:
    def area(self):
        raise NotImplementedError

class Rectangle(Shape):
    def __init__(self, w, h): self.w, self.h = w, h
    def area(self): return self.w * self.h

class Circle(Shape):
    def __init__(self, r): self.r = r
    def area(self): return 3.14159 * self.r ** 2

print(Rectangle(3, 4).area(), round(Circle(2).area(), 2))

# Stretch + Bonus
from dataclasses import dataclass

@dataclass(order=True)
class Vector:
    x: int
    y: int

print(Vector(1, 2) == Vector(1, 2))          # True
print(sorted([Vector(3, 0), Vector(1, 9)]))  # ordered by (x, y)
```
