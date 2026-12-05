# Code Fixes Applied to lab-python-error-handling.ipynb

## Issues Fixed

### 1. **`calculate_total_price` Function - Incomplete Loop**
**Problem:**
- The function only asked for price and quantity once, then returned immediately
- It didn't process all products in the customer orders
- It stored quantities as strings, causing type errors in `calculate_order_statistics`

**Fix:**
- Added a loop to iterate through ALL products in `customer_orders`
- Properly convert both `price` (float) and `quantity` (int) to their correct types
- Accumulate the total by multiplying price × quantity for each product
- Added validation to check for negative prices and quantities
- Use a `valid_input` flag to keep prompting until valid data is entered
- Return the accumulated `total` and the complete `order_receipt` dictionary

**Before:**
```python
def calculate_total_price(customer_orders):
    order_receipt = {}
    for product in customer_orders:
        price = input(f"Enter the price for {product}: ")
        quantity = input(f"Enter the quantity for {product}: ")
        order_receipt[product] = quantity
        try:
            price = float(price)
            quantity = int(quantity)
            total = price * quantity
            return total, order_receipt  # ❌ Returns after first product!
        except ValueError:
            print("Error: Price must be a number and quantity must be an integer.")
            return None
```

**After:**
```python
def calculate_total_price(customer_orders):
    order_receipt = {}
    total = 0
    
    for product in customer_orders:
        valid_input = False
        while not valid_input:
            try:
                price = float(input(f"Enter the price for {product}: "))
                quantity = int(input(f"Enter the quantity for {product}: "))
                
                if price < 0:
                    print("Error: Price cannot be negative. Please enter a valid price.")
                    continue
                if quantity < 0:
                    print("Error: Quantity cannot be negative. Please enter a valid quantity.")
                    continue
                    
                order_receipt[product] = quantity  # ✅ Stored as integer
                total += price * quantity  # ✅ Accumulates total
                valid_input = True
                
            except ValueError:
                print("Error: Price must be a number and quantity must be an integer.")
    
    return total, order_receipt  # ✅ Returns after processing ALL products
```

### 2. **`calculate_order_statistics` Function - Type Error**
**Problem:**
- Error: `TypeError: unsupported operand type(s) for +: 'int' and 'str'`
- This occurred because `order_receipt` contained STRING values from the old `calculate_total_price` function
- The `sum()` function tried to add integers (from inventory.values()) with strings (from order_receipt.values())

**Root Cause:**
The old `calculate_total_price` function stored quantities as strings: `order_receipt[product] = quantity` (before conversion)

**How Fix Resolves It:**
Now `calculate_total_price` properly stores quantities as integers: `order_receipt[product] = quantity` (after converting to int)

This allows `calculate_order_statistics` to work correctly:
```python
def calculate_order_statistics(order_receipt, inventory):
    total_products_ordered = sum(order_receipt.values())  # ✅ Now sums integers!
    percentage_products_ordered = (total_products_ordered / sum(inventory.values())) * 100
    return total_products_ordered, percentage_products_ordered
```

## Summary of Changes
✅ Fixed `calculate_total_price` to loop through ALL products  
✅ Fixed quantity conversion to integer (not string)  
✅ Added error handling for negative prices and quantities  
✅ Resolved TypeError in `calculate_order_statistics`  
✅ Proper total accumulation across all orders  

The code now correctly:
- Asks for price and quantity for EACH product in customer orders
- Stores quantities as integers
- Calculates the correct total price
- Computes order statistics without errors
