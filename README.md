# EXERCISES-USING-CONDITIONAL-AND-LOOP
name= input("enter student name:")
roll=input("enter roll number:")
course=input("enter course name:")
print("\nEnter marks out of 100:\n")
s1=int (input("subject1:"))
s2=int (input("subject2:"))
s3=int (input("subject3:"))
s4=int (input("subject4:"))
s5=int (input("subject5:"))
total = s1+s2+s3+s4+s5
percentage = total/5
if percentage >= 90:
    grade = "A+"
elif percentage >= 80:
    grade = "A"
elif percentage >= 70:
    grade ="B+"
elif percentage >= 60:
    grade = "B"
elif percentage >= 50:
    grade = "C"
else:
      grade= "fail"
print("\n============== STUDENT MARKSHEET ==============")
print("Name        :", name)
print("Roll Number :", roll)
print("Course      :", course)
print("-----------------------------------------------")
print("Subject 1   :", s1)
print("Subject 2   :", s2)
print("Subject 3   :", s3)
print("Subject 4   :", s4)
print("Subject 5   :", s5)
print("-----------------------------------------------")
print("Total Marks :", total)
print("Percentage  :", percentage, "%")
print("Grade       :", grade)
print("===============================================")



            


OUTPUT
enter student name:athmika
enter roll number:10
enter course name:cs

Enter marks out of 100:

subject1:90
subject2:80
subject3:95
subject4:100
subject5:85

============== STUDENT MARKSHEET ==============
Name        : athmika
Roll Number : 10
Course      : cs
-----------------------------------------------
Subject 1   : 90
Subject 2   : 80
Subject 3   : 95
Subject 4   : 100
Subject 5   : 85
-----------------------------------------------
Total Marks : 450
Percentage  : 90.0 %
Grade       : A+
===============================================

