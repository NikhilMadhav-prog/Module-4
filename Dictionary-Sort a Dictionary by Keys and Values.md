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
dictionary = {'c': 'apple', 'a': 'cherry', 'b': 'banana'}

sorted_keys = dict(sorted(dictionary.items()))

sorted_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))

print("Original dictionary:", dictionary)
print("Dictionary sorted by keys:", sorted_keys)
print("Dictionary sorted by values:", sorted_values)
```

## Sample Output

```text
Original dictionary: {'c': 'apple', 'a': 'cherry', 'b': 'banana'}
Dictionary sorted by keys: {'a': 'cherry', 'b': 'banana', 'c': 'apple'}
Dictionary sorted by values: {'c': 'apple', 'b': 'banana', 'a': 'cherry'}
```

## Result

Thus, the Python program to sort a dictionary's keys and values in alphabetical order was executed successfully.
