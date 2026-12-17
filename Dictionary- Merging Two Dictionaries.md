## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program

```
# Define two dictionaries
dict1 = {'a': 1, 'b': 2, 'c': 3}
dict2 = {'c': 4, 'd': 5, 'e': 6}

# Function to merge two dictionaries using ** unpacking
def merge(d1, d2):
    merged_dict = {**d1, **d2}
    return merged_dict

# Call the merge() function and print the result
result = merge(dict1, dict2)
print("Dictionary 1:", dict1)
print("Dictionary 2:", dict2)
print("Merged Dictionary:", result)
```

## Output
```
Dictionary 1: {'a': 1, 'b': 2, 'c': 3}
Dictionary 2: {'c': 4, 'd': 5, 'e': 6}
Merged Dictionary: {'a': 1, 'b': 2, 'c': 4, 'd': 5, 'e': 6}
```
## Result
Thus, the Python program to merge two dictionaries using the ** unpacking operator and the merge() function was successfully implemented and executed. Notice that for the duplicate key 'c', the value from dict2 (4) overwrote the value from dict1 (3).
