# human-resource-management-system-HRMS-
Human Resource Management System (HRMS) Project Objective  Develop a web-based system that helps organizations manage employees, attendance, leave requests, payroll, and performance records.
# project structure 
(hrms/
├── manage.py
├── hrms/
│   ├── settings.py
│   ├── urls.py
│   └── ...
├── employees/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── templates/
├── attendance/
├── leave_management/
├── payroll/
├── accounts/
└── requirements.txt)
CREATE TABLE employees (
    employee_id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    email VARCHAR(100) UNIQUE,
    phone VARCHAR(20),
    position VARCHAR(100),
    salary DECIMAL(10,2),
    hire_date DATE
);
<?php
$conn = new mysqli("localhost", "root", "", "hrms");

$result = $conn->query("SELECT * FROM employees");

while($row = $result->fetch_assoc()){
    echo $row['first_name'] . " " . $row['last_name'] . "<br>";
}
?>
# core employee model
 # python
from django.db import models

class Department(models.Model):
    name = models.CharField(max_length=100)

    def __str__(self):
        return self.name


class Employee(models.Model):
    first_name = models.CharField(max_length=100)
    last_name = models.CharField(max_length=100)
    email = models.EmailField(unique=True)
    phone = models.CharField(max_length=20)
    department = models.ForeignKey(
        Department,
        on_delete=models.SET_NULL,
        null=True
    )
    position = models.CharField(max_length=100)
    salary = models.DecimalField(
        max_digits=10,
        decimal_places=2
    )
    hire_date = models.DateField()

    def __str__(self):
        return f"{self.first_name} {self.last_name}"
        
  # Attendance Model
# python
        from django.db import models
from employees.models import Employee

class Attendance(models.Model):
    employee = models.ForeignKey(
        Employee,
        on_delete=models.CASCADE
    )
    date = models.DateField()
    check_in = models.DateTimeField()
    check_out = models.DateTimeField(
        null=True,
        blank=True
    )

    def __str__(self):
        return f"{self.employee} - {self.date}"

   # leave model
   # Python
        from django.db import models
from employees.models import Employee

class LeaveRequest(models.Model):
    STATUS_CHOICES = (
        ('Pending', 'Pending'),
        ('Approved', 'Approved'),
        ('Rejected', 'Rejected'),
    )

    employee = models.ForeignKey(
        Employee,
        on_delete=models.CASCADE
    )
    leave_type = models.CharField(max_length=50)
    start_date = models.DateField()
    end_date = models.DateField()
    reason = models.TextField()
    status = models.CharField(
        max_length=20,
        choices=STATUS_CHOICES,
        default='Pending'
    )
  # payroll model
   # python
    from django.db import models
from employees.models import Employee

class Payroll(models.Model):
    employee = models.ForeignKey(
        Employee,
        on_delete=models.CASCADE
    )
    month = models.CharField(max_length=20)
    basic_salary = models.DecimalField(
        max_digits=10,
        decimal_places=2
    )
    allowance = models.DecimalField(
        max_digits=10,
        decimal_places=2,
        default=0
    )
    deduction = models.DecimalField(
        max_digits=10,
        decimal_places=2,
        default=0
    )

    @property
    def net_salary(self):
        return (
            self.basic_salary
            + self.allowance
            - self.deduction
        )
# dashboard view
# python
        from django.shortcuts import render
from employees.models import Employee
from attendance.models import Attendance
from leave_management.models import LeaveRequest

def dashboard(request):
    context = {
        'employees': Employee.objects.count(),
        'attendance': Attendance.objects.count(),
        'leaves': LeaveRequest.objects.count(),
    }
    return render(
        request,
        'dashboard.html',
        context
    )

   # dashboard template
   # html
   <!DOCTYPE html>
<html>
<head>
    <title>HRMS Dashboard</title>
</head>
<body>
    <h1>HRMS Dashboard</h1>

    <p>Total Employees: {{ employees }}</p>
    <p>Total Attendance Records: {{ attendance }}</p>
    <p>Total Leave Requests: {{ leaves }}</p>
</body>
</html>

# requirement
Django>=5.0
# create project
pip install django

django-admin startproject hrms
cd hrms

python manage.py startapp employees
python manage.py startapp attendance
python manage.py startapp leave_management
python manage.py startapp payroll
python manage.py migrate

python manage.py createsuperuser
python manage.py runserver



To get a full production-ready HRMS (all files, admin panel, authentication, Bootstrap UI, CRUD pages, attendance tracking, leave approval workflow, payroll generation, and reports), I can generate it module-by-module in subsequent messages because the complete source code is too large for one response.
