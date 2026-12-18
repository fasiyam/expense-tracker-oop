
### How the Project Works

When you run `main.py`, a simple text menu appears in your terminal:
1. Add an expense (amount, category like _Food_ or _Transport_, and payment method like _Cash_ or _bKash_).
2. Add an income (amount, category, and source like _Allowance_ or _Tutoring_).
3. View all transactions with clean formatted summaries.
4. Check your current balance and total spending by category.
5. Save and load your data from a `data.json` file so nothing disappears when you close the terminal.

### Class Structure Diagram

![Class diagram](Pasted image 20261218231731.png)


### What Goes Inside Each Class

| **Class**     | **Attributes (Data)**                 | **Methods (Actions)**                                                         | **OOP Concept Practiced**                                 |
| ------------- | ------------------------------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------- |
| `Transaction` | `_amount`, `category`, `date`, `note` | `get_amount()`, `to_dict()`, `summary()`                                      | **Encapsulation** (keep `_amount` positive)               |
| `Expense`     | `payment_method` (+ inherited fields) | `summary()`, `to_dict()`                                                      | **Inheritance & Polymorphism** (overrides parent methods) |
| `Income`      | `source` (+ inherited fields)         | `summary()`, `to_dict()`                                                      | **Inheritance & Polymorphism**                            |
| `Tracker`     | `transactions` (list), `filename`     | `add_transaction()`, `get_balance()`, `category_totals()`, `save()`, `load()` | **Composition** (objects working together)                |


### Step-by-Step Build Order

#### **1.Build Transaction in models.py:**Start with just the base class.
Write `Transaction` with `__init__`, `get_amount()`, and a simple `summary()` method. Add a quick check so negative or zero amounts raise a `ValueError`—that gives you real encapsulation right away.

#### **2.Add Expense and Income subclasses:**
In the same file, make both classes inherit from `Transaction` using `super().__init__(...)`. Add `payment_method` to `Expense` and `source` to `Income`, then customize each class's `summary()` method.

#### **3.Create Tracker in tracker.py:**
Build `Tracker` with an empty list `self.transactions = []`. Add `add_transaction()`, `show_all()`, and `get_balance()` (add all `Income` amounts, subtract all `Expense` amounts). Test it with 2–3 hard-coded objects first before building any menu.

#### **4.Wire up the terminal menu in main.py:**
Create a `while True` loop that prints your options, takes `input()`, creates `Expense` or `Income` objects from what the user typed, and passes them to `tracker`.

#### **5.Add JSON saving and loading:**
Add `to_dict()` to each transaction class, then add `save()` and `load()` to `Tracker` using Python's built-in `json` module. When `load()` reads a dictionary back, check its `"type"` key (`"expense"` or `"income"`) to rebuild the right object.

