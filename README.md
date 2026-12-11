# Data Analysis Assignment1
# Title:
# Data Analysis Using NumPy and Pandas
## Overview:
  This Assignment demonstrates the use of NumPy and Pandas for performing data analysis tasks. It covers array operations, data manipulation, indexing, slicing, filtering, grouping, and statistical analysis. The assignment helps build a strong foundation in Python data analysis by working with real-world style datasets. Based on the assignment requirements in Python DA Assignment 1 - Data Analysis using NumPy and Pandas.pdf.
## Objective:
* Understand NumPy array creation and operations.
* Perform numerical computations on data.
* Learn Pandas Series and DataFrame manipulation.
* Apply indexing, slicing, filtering, and aggregation techniques.
* Analyze and summarize datasets using Python.
## Technologies Used:
* Python 3
* NumPy
* Pandas
## Assignment Task:
### 1. Create a 1D NumPy Array: 
### Create a 1D NumPy array named temperatures_w1 for Week 1 with the following values:  
* [22.5, 25.3, 20.8, 23.4, 26.1, 24.8, 21.9]
* In this assignment, a list of daily average temperatures recorded in Celsius for Week 1 is stored in a one-dimensional NumPy array named temperatures_w1.

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/99083d81-aed2-4c62-a95d-eb3d4de34733" />


### 2. Inspection and Properties: 
### Inspect the shape, data type, and the number of elements in the array. 
* Inspect the shape of the temperatures_w1 array.
* Use NumPy(Numerical Python) to inspects the shape, data type and total number of elements in the temperature array.
* NumPy as np is mainly used for mathematical calculations.
 
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/865f2ab9-4154-4a7d-929b-d3360d211f54" />

### shape
* temperatures_w1.shape
* It returns the number of rows and columns in this array.
### data type
* temperatures_w1.dtype
* It returns the which type of data stored in this array.
### len
* len(temperatures_w1)
* temperatures_w1.size
* It returns the total number of elements in this dataset.
### 3. Array Operations: 
#### Convert the temperatures_w1 from Celsius to Fahrenheit using the formula: Fahrenheit = (Celsius * 9/5) + 32 
#### Find the maximum, minimum, and mean temperatures for the week.

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/61ceb1f6-b6f0-46ef-a78c-d3be59358714" />


* Fahrenheit in temperatures as:[72.5  77.54 69.44 74.12 78.98 76.64 71.42]
* Maximum Temperature : 26.1
* Minimum Temperature : 20.8
* Mean Temperature : 23.542857142857144
### 4. Array Slicing and Indexing: 
#### Extract the temperatures for the first three days of the week.

* first_three_days temperatures : [22.5 25.3 20.8]

#### Extract the temperatures for the weekend (last two days). 
* last_two_days temperatures : [24.8 21.9]

#### Extract the temperatures for the middle three days of the week. 
* Middle_three_days temperatures : [20.8 23.4 26.1]

<img width="940" height="717" alt="image" src="https://github.com/user-attachments/assets/e9c0625b-b93a-4450-b0f9-9d0d3ef6a073" />


### 5. Create a 2D Array: 
### Create a 2D NumPy array named temperatures where each row represents temperatures for a different week:  
* Row 1: [22.5, 25.3, 20.8, 23.4, 26.1, 24.8, 21.9] (Week 1)  
* Row 2: [19.2, 22.5, 21.3, 24.0, 23.5, 22.8, 20.1] (Week 2)
<img width="885" height="574" alt="image" src="https://github.com/user-attachments/assets/7b11e9fa-a440-434a-b5e0-22f758d9c66a" />

### 6. Inspect and slice the 2D Array: 
#### Inspect and print the shape, data type, and total number of elements in the temperatures array. 
#### Extract the temperatures for each week and the weekends (last two days) for both weeks.
<img width="940" height="579" alt="image" src="https://github.com/user-attachments/assets/0eb1b8bb-070d-4850-a720-97dfbc1ca792" />


* 2D Array (temperatures) :[[22.5 25.3 20.8 23.4 26.1 24.8 21.9]
 [19.2 22.5 21.3 24.  23.5 22.8 20.1]]

* Weekends for both weeks:[[24.8 21.9]
                           [22.8 20.1]]

### Pandas Series:   
### 1. Creating Pandas Series: 
#### Create a Pandas Series named marks with the following data: 
#### Marks: 95, 92, 89, 85, 80
#### Custom Indices: 'Rank1', 'Rank2', 'Rank3', 'Rank4', 'Rank5'
* Rank1    95
* Rank2    92
* Rank3    89
* Rank4    85
* Rank5    80
* dtype: int64

<img width="873" height="559" alt="image" src="https://github.com/user-attachments/assets/94a78fa2-8628-4c47-897b-c6ecce1fde4e" />

### 2. Indexing and Slicing: 
#### Use the integer index position to access the mark of the 1st rank student.
* Mark of the 1st rank student: 95
   
#### Use the loc accessor to retrieve the marks of the top 3 ranks by specifying their index labels.
* Rank1    95
* Rank2    92
* Rank3    89
* dtype: int64
  
#### Use the iloc accessor to retrieve the mark of the 3rd rank student.
* Mark of the 3rd rank student:89
  
#### Apply a boolean mask to filter the Series and retrieve the ranks where the marks are greater than 90.
* Rank1    95
* Rank2    92
* dtype: int64

  
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/579e58c2-b200-4e14-8709-32ebc545975f" />

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/c91dd191-2b6a-44ac-b04a-0a922effc7be" />


### 3. Manipulating Series: 
#### Modify the mark of the student with the 1st rank to 100.
* Rank1    100
* Rank2     92
* Rank3     89
* Rank4     85
* Rank5     80
* dtype: int64

#### Remove the entry corresponding to the last rank from the Series.
* Rank1    100
* Rank2     92
* Rank3     89
* Rank4     85
* dtype: int64
  
#### Compute the CGPA by dividing each mark in the Series by 10.
* Rank1    10.0
* Rank2     9.2
* Rank3     8.9
* Rank4     8.5
* dtype: float64

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/b7d0402e-8cef-4950-a3d5-4071fce494b8" />













