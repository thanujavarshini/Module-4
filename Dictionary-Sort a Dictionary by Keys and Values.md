# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
```python
data = {
    "banana": "yellow",
    "apple": "red",
    "mango": "orange",
    "cherry": "crimson"
}

# Sort alphabetically by keys
sorted_by_keys = dict(sorted(data.items()))

# Sort alphabetically by values
sorted_by_values = dict(sorted(data.items(), key=lambda item: item[1]))

print("Original Dictionary:", data)
print("Sorted by Keys:", sorted_by_keys)
print("Sorted by Values:", sorted_by_values)
```

## Sample Output
```
Original Dictionary: {'banana': 'yellow', 'apple': 'red', 'mango': 'orange', 'cherry': 'crimson'}
Sorted by Keys: {'apple': 'red', 'banana': 'yellow', 'cherry': 'crimson', 'mango': 'orange'}
Sorted by Values: {'cherry': 'crimson', 'mango': 'orange', 'apple': 'red', 'banana': 'yellow'}
```
## Result
The Python program successfully sorts the dictionary alphabetically by both keys and values using sorted() and dict().
