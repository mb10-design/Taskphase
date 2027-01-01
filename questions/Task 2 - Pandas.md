# Task 2 – Pandas Question Bank

All questions are practical and coding-based. Create the required DataFrames within your program; no external datasets or files are needed.

## Easy

1. Create a DataFrame containing the names, ages and marks of five students.
2. Create a DataFrame using the following dictionary and display students who scored more than 75:
   ```python
   data = {
       "Name": ["Aman", "Riya", "Karan", "Neha"],
       "Marks": [78, 92, 65, 88],
       "Age": [19, 20, 19, 21]
   }
   ```
3. Create a DataFrame containing product names, prices and quantities. Add a column that calculates the total cost of each product.
4. Display the first three and last two rows of a DataFrame containing at least six records.
5. Sort a student DataFrame by marks in descending order.
6. Add a column named `Result` that contains `Pass` or `Fail` based on whether each student's marks are at least 40.
7. Create a DataFrame with missing values and replace the missing numerical values with zero.
8. Create a DataFrame with duplicate rows and remove the duplicate records.

## Intermediate

1. Create a DataFrame containing 10 employees, their departments and salaries. Calculate the average salary of each department.
2. Create two DataFrames containing student details and examination results. Merge them using roll number.
3. Create a DataFrame containing product prices and quantities. Calculate total cost and display the three products with the highest total cost.
4. Create a DataFrame containing five subjects and the marks of at least five students. Calculate each student's total and average marks.
5. Create a DataFrame with missing values in numerical and categorical columns. Fill numerical missing values with the column mean and categorical missing values with the most frequent value.
6. Create a DataFrame containing dates and sales values for at least 10 days. Calculate total sales for each month.
7. Given a DataFrame containing employee names, departments and salaries, display employees earning more than their own department's average salary.
8. Create a DataFrame with at least 10 records and identify duplicate entries based on a selected column.

## Advanced

1. Create a DataFrame containing 20 students and their marks in five subjects. Calculate total marks, assign ranks and display the top five students.
2. Create two DataFrames with partially overlapping student records. Merge them and identify records that exist in only one DataFrame.
3. Create a sales DataFrame containing product, category, quantity and price. Generate a pivot table showing total revenue for each category and product.
4. Generate a DataFrame containing 100 numerical values, including a few deliberately inserted outliers. Detect the outliers using the IQR method and replace them with the median.
5. Create a DataFrame containing attendance records for 10 employees over 30 days. Calculate each employee's attendance percentage and identify employees below 75%.
6. Generate a DataFrame containing daily battery readings and flight durations for 30 simulated drone flights. Calculate battery consumption per minute and identify flights with unusually high consumption.
7. Create a function that accepts a DataFrame, identifies numerical and categorical columns, handles missing values and returns a cleaned DataFrame.
8. Build a complete data-processing pipeline that generates a DataFrame, cleans it, removes duplicates, handles missing values and produces a summary report.
