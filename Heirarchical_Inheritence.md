# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
~~~

class Details:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def getName(self):
        return self.name

    def getAge(self):
        return self.age


class Employee(Details):
    def __init__(self, name, age, employee_id, department):
        super().__init__(name, age)
        self.employee_id = employee_id
        self.department = department

    def getEmployeeDetails(self):
        print("\n--- Employee Details ---")
        print("Name:", self.getName())
        print("Age:", self.getAge())
        print("Employee ID:", self.employee_id)
        print("Department:", self.department)


class Patient(Details):
    def __init__(self, name, age, patient_id, disease):
        super().__init__(name, age)
        self.patient_id = patient_id
        self.disease = disease

    def getPatientDetails(self):
        print("\n--- Patient Details ---")
        print("Name:", self.getName())
        print("Age:", self.getAge())
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)


# Input Employee data
emp_name = input("Enter Employee Name: ")
emp_age = int(input("Enter Employee Age: "))
emp_id = input("Enter Employee ID: ")
emp_dept = input("Enter Employee Department: ")

# Input Patient data
pat_name = input("\nEnter Patient Name: ")
pat_age = int(input("Enter Patient Age: "))
pat_id = input("Enter Patient ID: ")
pat_disease = input("Enter Patient Disease: ")

emp = Employee(emp_name, emp_age, emp_id, emp_dept)
pat = Patient(pat_name, pat_age, pat_id, pat_disease)

emp.getEmployeeDetails()
pat.getPatientDetails()

~~~
## Sample Output
<img width="608" height="656" alt="{32A7D492-D774-4317-A109-F51454C4E342}" src="https://github.com/user-attachments/assets/e0644d0a-7e64-4457-83e7-bf79bc7eed47" />

## Result

Thus, the Python program that demonstrates hierarchical inheritance using a base class Details and two derived classes Employee and Patient was written and executed successfully.
