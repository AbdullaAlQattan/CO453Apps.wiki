# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
### Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
3. Calculate and display the mean mark, the minimum mark and the maximum mark
4. Calculate and display a grade profile (the percentage of students obtaining each grade)     
5. A Mobile phone version of the App which can save, open and edit the student and their marks

[This is a key tutorial illustrating how to create an SQL Database from C# classes based on Contoso University](https://docs.microsoft.com/en-gb/aspnet/core/data/ef-mvc/intro?view=aspnetcore-5.0)     

[You can add a Google Chart to the Web Version](https://github.com/BNU-CO453/ConsoleApps15/wiki/Adding-Google-Charts)
![Google Pie Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03%20Pie%20Chart.jpg)

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram (12 Marks)
![Screen Shot](https://github.com/AbdullaAlQattan/CO453Apps/blob/master/ConsoleAppProject/Images/usecaseapp03.PNG)
### UML: Class Diagram (16 Marks)
![Screen Shot](https://github.com/AbdullaAlQattan/CO453Apps/blob/master/ConsoleAppProject/Images/GRADES%20CLASS%20DIAGRAM.PNG)

## Testing
### Example Screen Shots (36 Marks)
*Screen shots to be inserted by the student, should include examples of each of the features and the student's name*

![Screen Shot](https://github.com/AbdullaAlQattan/CO453Apps/blob/master/ConsoleAppProject/Images/Screenshot%202021-05-14%20at%2005.46.21.png)
![Screen Shot](https://github.com/AbdullaAlQattan/CO453Apps/blob/master/ConsoleAppProject/Images/Screenshot%202021-05-14%20at%2005.46.33.png)
### Results of Unit Testing (44 Marks)
*Unit testing screen shot to be inserted by the student*
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Accepting the name of the student dynamically will enable calculating the grades for any class of students.
2. Inputting grades with fraction value.
3. Accepting the number of students in a class can be made dynamically.
4. Calculate the top 3 grades in each class.
5. Calculate the top 3 students in each class.