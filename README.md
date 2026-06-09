# Customer Orders Inspection

This project is a beginner-friendly data analysis exercise using **Python**, **Pandas**, and **Google Colab**.
The goal was to explore an e-commerce dataset containing customer orders and practice some of the most common data inspection techniques used in real-world data analysis.
## What I Did
### Task 1: Load and Inspect the Data
* Loaded the `orders.csv` dataset into a Pandas DataFrame.
* Set `order_id` as the index column while loading the data.
* Displayed the first 5 and last 5 rows to get a quick overview of the dataset.
### Task 2: Explore the Dataset Structure
Using Pandas functions such as `df.info()` and null-value checks, I:
* Determined the number of rows and columns.
* Identified columns containing missing values.
* Checked data types for each column.
* Found columns that may require data type conversion before further analysis.
### Task 3: Statistical Analysis
Using `df.describe()`, I:
* Calculated summary statistics for numerical columns.
* Found the median value of `unit_price`.
* Examined whether the `unit_price` distribution appears to be skewed based on the summary statistics.
## Dataset Information
The dataset contains customer order information with the following fields:
* `order_id` – Unique order identifier
* `customer_name` – Customer name
* `product` – Product ordered
* `quantity` – Number of units ordered
* `unit_price` – Price per unit (INR)
* `order_date` – Date of order
* `status` – Order status
## Tools Used
* Python
* Pandas
* Google Colab
* GitHub
## What I Learned
This exercise helped me understand:
* How to load CSV files using Pandas
* The difference between indexes and columns
* How to inspect dataset structure using `df.info()`
* How to identify missing values
* How to generate statistical summaries with `df.describe()`
* How to interpret measures such as median, quartiles, and skewness
This project was completed as part of my learning journey in data analysis and Pandas.
