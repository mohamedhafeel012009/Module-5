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
class Details:
   
    def getName(self):
    
        self.name = input("Enter name: ")

    
    def getAge(self):
        
        self.age = input("Enter age: ")


class Employee(Details):
    
    def getEmployeeDetails(self):
    
        self.getName()
        
        self.getAge()
        
        self.employee_id = input("Enter employee ID: ")
        
        self.department = input("Enter department: ")

   
    def display(self):
        
        print("\nEmployee Details")
        
        print("Name:", self.name)
        
        print("Age:", self.age)
        
        print("Employee ID:", self.employee_id)
        
        print("Department:", self.department)


class Patient(Details):
    
    def getPatientDetails(self):
    
        self.getName()
        
        self.getAge()
        
        self.patient_id = input("Enter patient ID: ")
        
        self.disease = input("Enter disease: ")

    
    def display(self):
        
        print("\nPatient Details")
        
        print("Name:", self.name)
        
        print("Age:", self.age)
        
        
        print("Patient ID:", self.patient_id)
        
        print("Disease:", self.disease)


e = Employee()

e.getEmployeeDetails()

e.display()

p = Patient()

p.getPatientDetails()

p.display()
## Sample Output
Enter name: Ravi

Enter age: 25

Enter employee ID: E101

Enter department: IT


Employee Details

Name: Ravi

Age: 25

Employee ID: E101

Department: IT


Enter name: Kumar

Enter age: 30

Enter patient ID: P101

Enter disease: Fever


Patient Details

Name: Kumar

Age: 30

Patient ID: P101

Disease: Fever


<img width="411" height="457" alt="Screenshot 2026-12-19 195638" src="https://github.com/user-attachments/assets/744ad687-b07a-403e-b42f-b50799c9b190" />

## Result
Thus, the Python program to demonstrate hierarchical inheritance using the base class Details and derived classes Employee and Patient was executed successfully.
