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
import math


def print_pascals_triangle(rows):
    for n in range(rows):
        print(" " * (rows - n - 1), end="")

        for k in range(n + 1):
            # Apply C(n, k) = n! / (k! * (n - k)!)
            val = math.factorial(n) // (
                math.factorial(k) * math.factorial(n - k)
            )
            print(val, end=" ")

        print()

num_rows = int(input("Enter the number of rows: "))
print_pascals_triangle(num_rows)
```

## Sample Output
<img width="390" height="422" alt="image" src="https://github.com/user-attachments/assets/fe06152b-fd66-4433-a313-88806b63e47f" />

## Result
The program successfully generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.
