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
dict1 = {'a': 10, 'b': 20}
dict2 = {'c': 30, 'd': 40}
def merge():
    dict3 = {**dict1, **dict2}
    print(dict3)
merge()
```

## Output
<img width="688" height="76" alt="Screenshot 2026-12-20 165717" src="https://github.com/user-attachments/assets/f243e4c1-1aa1-410c-9369-e530fa5b1682" />


## Result
Thus,the given program is executed Successfully.
