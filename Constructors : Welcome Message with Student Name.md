# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Use `startswith('T')` to check whether the line begins with `'T'`.
   - If the line does **not** start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program

```python
count = 0

f = open("story.txt", "r")
for line in f:
    if not line.startswith('T'):
        count += 1
f.close()

print("Number of lines not starting with 'T':", count)
```

## 📤 Output

Assuming `story.txt` contains:

```text
The sun rises in the east.
It sets in the west.
Time flies fast.
Birds fly in the sky.
```

the output is:

```text
Number of lines not starting with 'T': 2
```

## ✅ Result
The Python program to count the lines in `story.txt` that do not start with the letter `'T'` was written and executed successfully.
