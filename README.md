# Discount Calculator Function (Python)

## Overview
This project contains a simple Python function that calculates the final price of an item after applying a percentage discount. It also includes input validation to ensure correct data types and valid discount ranges.

---

## Function Description

### `apply_discount(price, discount)`

This function takes two inputs:
- `price`: The original price of the item
- `discount`: The discount percentage to apply

It returns:
- The final price after applying the discount
- Or an error message if inputs are invalid

---

## Validation Rules

The function checks the following:

1. **Price must be a number**
   - Accepts: `int`, `float`
   - Rejects: strings, lists, etc.

2. **Discount must be a number**
   - Accepts: `int`, `float`
   - Rejects: non-numeric types

3. **Price must be greater than 0**
   - Rejects zero or negative values

4. **Discount must be between 0 and 100**
   - Rejects values below 0 or above 100

---

## Formula Used
discount_amount = price * (discount / 100)
final_price = price - discount_amount


---

## Example Usage

```python
def apply_discount(price, discount):
    if not isinstance(price, (int,float)):
        return('The price should be a number')
    if not isinstance(discount, (int,float)):
        return('The discount should be a number')
    if price <= 0:
        return('The price should be greater than 0')
    if discount < 0 or discount > 100:
        return('The discount should be between 0 and 100')
    
    discount_amount = price * (discount/100)
    final_price = price - discount_amount

    return final_price


# Example calls
print(apply_discount(100, 10))   # 90.0
print(apply_discount(250, 20))   # 200.0
print(apply_discount("100", 10)) # Error message