# Cash Register

A small Python model of a cash register for an e-commerce site, built for the Moringa Object Oriented Programming (OOP) Part 2 lab.

## Features

- Add items with a price and an optional quantity
- Set a percentage discount (a whole number from 0 to 100), validated by a property
- Apply the discount to the total
- Void the last transaction

## Screenshot

![All 14 tests passing](docs/tests-passing.png)

## Getting started

Requirements: Python 3 and pytest.

```bash
git clone git@github.com:whitestrick/oop-p2-cash-register-lab.git
cd oop-p2-cash-register-lab
pip install pytest
python3 -m pytest -q
```

## Usage

Run this from the project folder:

```python
from lib.cash_register import CashRegister

register = CashRegister(20)
register.add_item("macbook air", 1000)
register.apply_discount()          # After the discount, the total comes to $800.

register.add_item("mouse", 25, 2)
register.void_last_transaction()   # removes the two mice again

print(register.total, register.items)   # 800.0 ['macbook air']
```

## Methods

| Method | What it does |
| --- | --- |
| `CashRegister(discount=0)` | Creates a register. The discount is a whole number from 0 to 100, otherwise it prints `Not valid discount`. |
| `add_item(item, price, quantity=1)` | Adds price times quantity to the total, adds the item once per copy to `items`, and records the transaction. |
| `apply_discount()` | Takes the discount percentage off the total and prints the new total, or prints `There is no discount to apply.` |
| `void_last_transaction()` | Undoes the most recent purchase, or prints `There is no transaction to void.` |

## Project structure

```
lib/cash_register.py                  the CashRegister class
lib/testing/cash_register_test.py     the tests
```
