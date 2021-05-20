# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.
## Features
1. Output a heading and a introduction explaining the application
1. Allow the use a choice of imperial (weight in stones and pounds, height in feet and inches) or metric units (weight in Kg, and height in metres)
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below
5. Displays a message explaining to BAME groups their extra risks.
6. A Mobile Phone App version of the calculator

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Design
### UML Activity Diagram
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02_ActivityDiagram.jpg)
### UML Class Diagram (10 Marks)
![Screen Shot](https://github.com/AbdullaAlQattan/CO453Apps/blob/master/ConsoleAppProject/Images/BMI%20CLASS%20DIAGRAM%2001.PNG)

## Testing
### Console Screen Shots (12 Marks)
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    
  
![BMI Calculator](https://github.com/AbdullaAlQattan/CO453Apps/blob/7fec397f764c220d7c438d6e18f8ba8a3f6371d7/ConsoleAppProject/Images/Screenshot%202021-03-11%20at%2019.48.35.png)    

### Web Screen Shots (12 Marks)  
![Screen Shot](https://github.com/AbdullaAlQattan/CO453Apps/blob/master/ConsoleAppProject/Images/Screenshot%202021-05-10%20at%2018.10.15.png)
![Screen Shot](https://github.com/AbdullaAlQattan/CO453Apps/blob/master/ConsoleAppProject/Images/Screenshot%202021-05-12%20at%2014.18.29.png)
![Screen Shot](https://github.com/AbdullaAlQattan/CO453Apps/blob/master/ConsoleAppProject/Images/Screenshot%202021-05-12%20at%2014.18.47.png)
![Screen Shot](https://github.com/AbdullaAlQattan/CO453Apps/blob/master/ConsoleAppProject/Images/Screenshot%202021-05-12%20at%2014.19.05.png)

### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)
### Black Box **OR** Unit Tests (48 Marks)
Metric Units
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | lowest underweight | H=1.93, W=45.5 | 12 | 12.21509302263148 | Nearest decimal |
| 02 | highest underweight | H=1.57, W=45.5 | 18 | 18.45 | Nearest decimal |
| 03 | lowest normal | H= 1.6, W=56.8 | 18 | 22.1 | Nearest decimal |
| 04 | highest normal | H=1.6, W=59.1 | 24 | 23.08 | Nearest decimal |
| 05 | lowest overweight | H=1.52, W=70.5 | 25 | 30 | Eror |
| 06 | highest overweight | H=1.57, W=75 | 29 | 30 | Nearest decimal |
| 07 | lowest obese | H=1.57, W=79.5 | 30 | 32.25 | Nearest decimal |
| 08 | highest obese | H=1.54, W=84.1 | 39 | 35.46 | Eror |
| 09 | lowest extremely obese | H=1.54, W=90.9 | 40 | 38.32 | Rounded up |
| 10 | highest extremely obese | H=1.52, W=95.5 | 42 | 41.32 | Nearest decimal |

Imperial Units
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | lowest underweight | H=6'4", W=100 | 12 | 12.17 | Nearest decimal |
| 02 | highest underweight | H=5'2", W=100 | 18 | 18.28 | Nearest decimal |
| 03 | lowest normal | H= 5'3", W=125 | 18 | 22.14 | Eror |
| 04 | highest normal | H=5'3", W=130 | 24 | 23.02 | Nearest decimal |
| 05 | lowest overweight | H=5'0", W=155 | 25 | 30.26 | Eror |
| 06 | highest overweight | H=5'2", W=165 | 29 | 30.17 | Nearest decimal |
| 07 | lowest obese | H=5'2", W=175 | 30 | 30.004 | Nearest decimal |
| 08 | highest obese | H=5'1", W=185 | 39 | 34.95 | Eror |
| 09 | lowest extremely obese | H=5'1", W=200 | 40 | 37.75 | Eror |
| 10 | highest extremely obese | H=5'0", W=210 | 42 | 41.008 | Nearest decimal |

## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. We can add a drop-down box to select the units.
2. If both units are not imperial error an message will pop up.
3. Add in different gender.
4. Add in ethnic groups.
5. Add in a class for adults and another for children.