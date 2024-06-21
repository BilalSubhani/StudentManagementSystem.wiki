# Welcome to the StudentManagementSystem wiki!

## Introduction

A University Academics System will be used to manage the students enrolled in the specific courses. The code must be able to perform the given tasks as been included in the guide for the program to make. This program will perform several tasks such as giving the students details enrolled in the university, their enrollment and marks in the courses and there scores as well. The Transcript of students can also be generated through this code. These all tasks had to be done on the compiler and had to be displayed on the compiler screen and have to get or update the data from external files.

## UML 

![image](https://github.com/BilalSubhani/StudentManagementSystem/assets/139504369/ed382c7b-e3c2-4cba-a5ca-4738ce3a08b7)

## Guide

![image](https://github.com/BilalSubhani/StudentManagementSystem/assets/139504369/d0ce6337-70c8-4f36-b4b7-ac61a0243324)

***

## Features

### Password
***
When the program is executed and the compiler screen appears on the screen, the first thing to ask from the user is the password. If the password is correct, the code moves to the main menu and displays the “Main Menu”. 

`Password: 70131514`

Note: The code allows a user Three tries to enter the password. If the user is unable to enter the password, the code is terminated and the compiler would close the console window.

### Main Menu
***
The Main Menu displays all the functions of the code been held and displays them for the user.

The user has to input a number from 0 to 5 to perform several functions. 

Press 1: To Print all the Personal Details of all the students. <br>
Press 2: To Search the students in the record. <br>
Press 3: To Print Course Details. <br>
Press 4: To Print all the details of the students in a course according to user given Point Limit. <br>
Press 5: To generate Transcript (Results) of a student in a course. <br>
Press 0: To Exit the program.

![image](https://github.com/BilalSubhani/StudentManagementSystem/assets/139504369/e1540cb9-a2fd-460a-bf1d-47ff4433deac)

### Personal Details
***
This function is accessed by entering 1 from the main menu and then all the details of the students is been displayed on the screen. 

#### Contents:

• Roll Number. <br>
 `Roll Number is in the following format: “BSCS00000”.` <br>
• Student Name. <br>
• Date of Birth. <br>
 `The format for Date of Birth is: dd / mm / yyyy.` <br>
• Father Name. <br>
• Address. <br>
• Phone Number. <br> 
• Semester Type (F / S / G).  <br>
 `F is for Fall, S is for Spring, G is for Graduated.` <br>
• Batch Number. <br>
 `The format of Batch Number (B) is: “00”. `<br>
• Graduation Year (Expected years are included). <br> 
 `The format of Graduation year is: “00”. Whereas the graduation year also includes the expected year for those students as well who will pass in an expected year.` <br>
• Registration Number.<br> 
 `The format of the Registration number is: “BSCSXXXXX”.`

![image](https://github.com/BilalSubhani/StudentManagementSystem/assets/139504369/675d395d-7bcd-4af4-ad80-871dfb35ffe5)

### Search 
*** 

This function is responsible for searching a student in the record of the students and is accessed by pressing 2 in the main menu. 

If the student is not present in the record, the compiler would display that the student is not present in the record.

![image](https://github.com/BilalSubhani/StudentManagementSystem/assets/139504369/889ec608-948e-498a-a023-5b7b1c9bd867)

### Course Details
***
This function is responsible for displaying all the Details of the Courses and is accessed by pressing 3 in the main menu. First, all the courses would be displayed on the screen of the compiler. Then, the user has to enter a code of a course and all the students enrolled in that course would be displayed. If the user enters a wrong code, the compiler would print that the user entered a wrong 
code. 

![image](https://github.com/BilalSubhani/StudentManagementSystem/assets/139504369/d8e3cbc1-ce44-45ad-a64d-fc2acfa83685)

If the code is correct, the compiler would display all the details of all the students enrolled in that course and their marks as well as grade would be mentioned. 

![image](https://github.com/BilalSubhani/StudentManagementSystem/assets/139504369/acd7b9be-c288-4000-829e-a2a917a6aa42)

The name of the course and the credit hours are also mentioned. <br>
The code is able to find and calculate the Maximum Marks, Minimum Marks and the Average of the students in that particular course. 

### Course Details by Point limit
***
This function is accessed by the main menu by pressing 4 from the main menu. This function is responsible for finding all the students in the record above the passing marks (Point Limit) in that course. The point limit has to be taken as an input by the user. 

All of the students who had scored above the passing limit, would be displayed on the screen and the minimum, the maximum and the average would also be calculated accordingly. 

![image](https://github.com/BilalSubhani/StudentManagementSystem/assets/139504369/34f94d51-676b-44fa-bb97-399f517e860b)

### Transcript
***
This function is accessed by the main menu by pressing 5 from the main menu. This function is responsible for displaying all the records of a student in different courses. The user has to input the roll number in the same format of “BSCSXXXX” to search the student and get the results of the student in all the enrolled courses. 

#### Contents
1. Semester Type (Fall / Spring / Graduated) 
2. Name. 
3. Roll Number. 
4. Date of Birth. 
5. Registration number. 
6. Total Credit. 
7. Credit Hours. 
8. Points. 
9. Grade. 
10. CGPA. 
11. SGPA. 

All of the details would be printed on the compiler screen

![image](https://github.com/BilalSubhani/StudentManagementSystem/assets/139504369/c853ae12-1af7-41fe-addc-4f72b5d33cdc)