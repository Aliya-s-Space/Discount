# 💸 Discount Calculator

This is a basic Python script that calculates the discounted price of an item based on user input. The discount is only applied if the percentage is **20% or higher** — otherwise, the original price is returned.

## 🧮 How It Works

- The user is prompted to enter:
  - The **original price** of the item.
  - The **discount percentage**.
- If the discount percentage is **20% or more**, the script calculates and returns the new discounted price.
- If the discount is **less than 20%**, no discount is applied, and the original price is returned.

## 🧠 Logic Behind the Code

```python
if discount_percent >= 20:
    return price - (price * (discount_percent / 100))
else:
    return price

## 🚀How to Run the Script
- Make sure you have Python installed.
- Save the script as discount_calculator.py.
- Open a terminal or command prompt.
- Run the script:

✍️ Author
Name: Ivy Atieng
Year: 2025
Project: Python Discount Calculator
