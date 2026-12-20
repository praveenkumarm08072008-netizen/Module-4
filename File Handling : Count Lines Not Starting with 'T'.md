# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```
with open("story.txt", "r") as file:
    count = 0
    for line in file:
        # Check if the first character of the line is not 'T'
        if not line.startswith("T"):
            count += 1
print("Number of lines not starting with 'T':", count)
```

## Output
<img width="423" height="57" alt="Screenshot 2026-12-20 165800" src="https://github.com/user-attachments/assets/ec1dc33c-7c26-4b3f-af53-1eed331917f5" />


## Result
Thus,the given program is executed Successfully.
