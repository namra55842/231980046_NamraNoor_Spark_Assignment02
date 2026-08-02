# NYC Taxi Trip Analytics using Apache Spark

## Student Information

- Name: YOUR NAME
- Roll Number: YOUR ROLL NUMBER
- Course: Big Data Analytics (DS-313)
- Assignment: Assignment #3
- University: GIFT University

## Project Overview

This project analyzes the January 2024 NYC Yellow Taxi
Trip dataset using Apache Spark in Local Mode.

The implementation includes:

- Data loading
- Exploratory data analysis
- Data cleaning
- Spark DataFrame transformations
- Spark SQL queries
- Window functions
- Caching and repartitioning
- Execution-plan analysis
- Spark Web UI analysis

## Development Environment

- Python 3.11
- Java JDK 17
- Apache Spark / PySpark 3.5.9
- Jupyter Notebook
- Spark Master: local[*]

## Dataset

The project uses:

- Yellow Taxi Trip Records — January 2024
- NYC TLC Taxi Zone Lookup Table

## How to Run

1. Install Java JDK 17.
2. Install Python 3.11.
3. Create and activate a Python virtual environment.
4. Install dependencies:

   pip install pyspark==3.5.9 jupyter pandas pyarrow

5. Start Jupyter Notebook:

   jupyter notebook

6. Open notebook.ipynb.
7. Run all cells from top to bottom.
8. Open the Spark UI using the address printed by the notebook.

## Project Structure

- notebook.ipynb — Complete Spark implementation
- report.pdf — Assignment report
- execution_log.txt — System information and execution results
- screenshots/ — Output and Spark UI screenshots
- output/ — SQL query CSV files