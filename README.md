# Gaussian Elimination

## AIM:
To write a program to find the solution of a matrix using Gaussian Elimination.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm
1. Start the program and read the coefficient matrix and constant matrix.
2. Convert the matrix into upper triangular form using Gaussian elimination.
3. Apply back substitution to find the unknown values.
4. Display the solution of the given system of linear equations.


## Program:
```
/*
Program to find the solution of a matrix using Gaussian Elimination.
Developed by: ILAMARAN M
RegisterNumber: 26018720
*/
```
import sys

# Read all whitespace-separated numbers from input
tokens = sys.stdin.read().split()
n = int(tokens[0])
vals = list(map(float, tokens[1:]))

# Build the n x (n + 1) augmented matrix
a = []
idx = 0
for i in range(n):
    row = vals[idx : idx + n + 1]
    a.append(row)
    idx += n + 1

# Forward Elimination (without partial pivoting)
for i in range(n):
    if a[i][i] == 0.0:
        sys.exit("Divide by zero detected!")
    for j in range(i + 1, n):
        ratio = a[j][i] / a[i][i]
        for k in range(n + 1):
            a[j][k] = a[j][k] - ratio * a[i][k]

# Back Substitution
x = [0.0] * n
x[n - 1] = a[n - 1][n] / a[n - 1][n - 1]

for i in range(n - 2, -1, -1):
    x[i] = a[i][n]
    for j in range(i + 1, n):
        x[i] = x[i] - a[i][j] * x[j]
    x[i] = x[i] / a[i][i]

# Display output formatted to 2 decimal places
print(" ".join(f"X{i} = {x[i]:.2f}" for i in range(n)))

## Output:
<img width="1023" height="817" alt="Screenshot 2026-12-02 223809" src="https://github.com/user-attachments/assets/ad370e40-2d72-45c6-9efc-922b8aca67a3" />
<img width="1220" height="578" alt="Screenshot 2026-12-02 223825" src="https://github.com/user-attachments/assets/c633cd7d-17a7-4ba6-a05f-e54886c2719f" />

![gaussian elimination]()


## Result:
Thus the program to find the solution of a matrix using Gaussian Elimination is written and verified using python programming.

