# Cash Register OOP Lab

A Python object-oriented model for a point-of-sale cash register. This application simulates basic checkout operations, including adding items with prices and quantities, validating and applying percentage discounts, and voiding previous transactions.

## Features

* **Discount Validation**: Validates that any discount applied is an integer between `0` and `100` inclusive.
* **Item Management**: Tracks added items, quantities, and running subtotal using `add_item(item, price, quantity)`.
* **Discount Calculation**: Deducts a percentage discount from the current register total using `apply_discount()`.
* **Transaction Voiding**: Reverses the most recent transaction and updates both the item list and total using `void_last_transaction()`.

## Project Structure

```text
├── lib/
│   └── cash_register.py   # CashRegister class implementation
├── testing/               # Automated pytest suite
├── assets/                # Screenshots of test results
└── README.md              # Project documentation
```

## Setup and Usage

1. **Clone the repository**
   ```bash
   git clone <your-repository-url>
   cd <repository-folder>
   ```

2. **Run the automated tests**
   ```bash
   pytest
   ```

## Example Usage

```python
from lib.cash_register import CashRegister

register = CashRegister(discount=20)

register.add_item("Apple", 1.50, 4)
register.add_item("Bread", 3.00, 1)

register.apply_discount()
print(register.total)  

register.void_last_transaction()
```

## Test Results

![Passing Tests](tests-passed.png)