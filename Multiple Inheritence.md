# Arithmetic Operations Using Multiple Inheritance in Python

This Python program demonstrates **multiple inheritance** by performing basic arithmetic operations — Addition, Subtraction, and Division — using three classes.

## 🎯 Aim

To write a Python program to calculate **Add, Sub & Division** using **Multiple Inheritance**.

## 🧠 Algorithm

1. **Define `Calculation1` class**
   - Contains `Summation(a, b)` method to return the sum of two numbers.
2. **Define `Calculation2` class**
   - Contains `Subtraction(a, b)` method to return the difference of two numbers.
3. **Define `Derived` class**
   - Inherits from both `Calculation1` and `Calculation2`.
   - Contains `Division(a, b)` method to return the division result.
4. **Input**
   - Prompt the user to enter two numbers.
5. **Process**
   - Create an object of the `Derived` class.
   - Call `Summation`, `Subtraction`, and `Division` methods.
6. **Output**
   - Display the results of the three operations.

## 💻 Program 
~~~

class Calculation1:
    def Summation(self, a, b):
        return a + b


class Calculation2:
    def Subtraction(self, a, b):
        return a - b


class Derived(Calculation1, Calculation2):
    def Division(self, a, b):
        return a / b


a = int(input("Enter the first number: "))
b = int(input("Enter the second number: "))

d = Derived()
print("Addition:", d.Summation(a, b))
print("Subtraction:", d.Subtraction(a, b))
print("Division:", d.Division(a, b))
~~~
## Output Example
<img width="350" height="274" alt="{FBEDBEEC-B45B-4562-BFDD-F5BF6FC1894A}" src="https://github.com/user-attachments/assets/ed697f6a-ca14-432e-a94a-ef2b70afab8d" />

## Result
Thus, the Python program that performs addition, subtraction, and division using multiple inheritance (Calculation1, Calculation2, and Derived) was written and executed successfully.
