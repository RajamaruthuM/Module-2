# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
```
rows = int(input())
c = 1

for i in range(1, rows+1):
    for j in range(1, rows-i+1):
        print(" ",end="")
    for z in range(0, i):
        if z==0 or i==0:
            c = 1
        else:
            c = c * (i - z)//z
        print(c, end = " ")
    print()
```
##  Output

<img width="621" height="397" alt="image" src="https://github.com/user-attachments/assets/12081c21-c6b3-4e9b-a47b-0d89c8b3ac9c" />

## Result
Thus, the Python program that defines a lambda function which takes two arguments a , b and c, and returns their sum is successfully completed.
