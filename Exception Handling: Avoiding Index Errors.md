# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
```
# Define a list with some integer elements
list1 = [10, 20, 30, 40, 50]

try:
    # Attempt to access an index that is out of range
    element = list1[5]
    print("Element at index 5:", element)
except IndexError:
    # Catch the IndexError and print the custom message
    print("You're out of list range")
```
## Output
```
You're out of list range
```

## Result
Thus, the Python program to handle an IndexError when attempting to access an element beyond the available range of a list using a try-except block was successfully implemented and executed.
