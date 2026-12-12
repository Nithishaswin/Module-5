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

## 🧾 Program

```python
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
        Details.__init__(self, name, age)
        self.employee_id = employee_id
        self.department = department

    def getEmployeeDetails(self):
        print("Employee Details")
        print("Name:", self.getName())
        print("Age:", self.getAge())
        print("Employee ID:", self.employee_id)
        print("Department:", self.department)


class Patient(Details):
    def __init__(self, name, age, patient_id, disease):
        Details.__init__(self, name, age)
        self.patient_id = patient_id
        self.disease = disease

    def getPatientDetails(self):
        print("Patient Details")
        print("Name:", self.getName())
        print("Age:", self.getAge())
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)


print("Enter Employee Details")
name = input("Name: ")
age = int(input("Age: "))
emp_id = input("Employee ID: ")
dept = input("Department: ")
emp = Employee(name, age, emp_id, dept)

print("\nEnter Patient Details")
name = input("Name: ")
age = int(input("Age: "))
pat_id = input("Patient ID: ")
disease = input("Disease: ")
pat = Patient(name, age, pat_id, disease)

print()
emp.getEmployeeDetails()
print()
pat.getPatientDetails()
```

## 📤 Sample Output

```text
Enter Employee Details
Name: Arun
Age: 30
Employee ID: E101
Department: Sales

Enter Patient Details
Name: Meena
Age: 45
Patient ID: P202
Disease: Fever

Employee Details
Name: Arun
Age: 30
Employee ID: E101
Department: Sales

Patient Details
Name: Meena
Age: 45
Patient ID: P202
Disease: Fever
```

## ✅ Result

The Python program to demonstrate hierarchical inheritance using the base class `Details` and the derived classes `Employee` and `Patient` was written and executed successfully.
