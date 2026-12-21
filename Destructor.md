# Destructor in Python

This project demonstrates how to implement a **destructor** in Python using a simple class.

## 🚀 Overview

The program defines a class `Demo` with:

- A **constructor** `__init__` that initializes an instance variable and prints a message.
- A **destructor** `__del__` that prints a message when the object is destroyed.

## 🧠 Algorithm

1. Define a class named `Demo`.
2. Inside the class, define the `__init__` method:
   - Initialize an instance variable `status` with the value `"Alive"`.
   - Print the value of `status`.
3. Define the `__del__` method:
   - Print a message indicating the object is being destroyed.
4. Outside the class:
   - Create an instance of the `Demo` class.
   - Delete the object using the `del` keyword.
## Program
~~~
class Demo:
    def __init__(self):
        self.status = "Alive"
        print(self.status)

    def __del__(self):
        print("Object is destroyed")

obj = Demo()
del obj
~~~

## 🧪 Output
<img width="362" height="195" alt="{2F166CA9-66D7-49AB-80FC-37F8E2135E42}" src="https://github.com/user-attachments/assets/b17668b0-666e-4a41-9951-c3a4745ad371" />

## Result
Thus, the Python program that demonstrates how to implement a destructor (__del__) in a class and destroy an object using the del keyword was written and executed successfully.
