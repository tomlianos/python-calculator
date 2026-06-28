# Python Calculator

A simple calculator module with basic arithmatic operations.

## Features

- Addition
- Subtraction
- Multipication
- Division (with zero-division protection)

## Usage

```python
from calculator import add, subtract, multiply, divide

result = add(2, 3)       # 5
result = divide(10, 2)   # 5.0
```

## Running Tests

```
python -m pytest test_calculator.py
```
