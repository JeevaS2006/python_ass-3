# Python Assignment 3: Loops, Control Statements & Functions

## 📌 Project Overview

This assignment focuses on implementing Python loops, control statements, and functions through practical programming exercises.

It includes a number guessing game, a multiplication table generator, and a BMI calculator. These programs help develop logical thinking, problem-solving skills, and an understanding of reusable Python code.

## 🎯 Objectives

- Understand iteration using `while` and `for` loops.
- Practice control statements such as `break`, `continue`, and `else`.
- Create and use Python functions.
- Work with user input and conditional logic.
- Apply Python programming concepts to practical problems.

## 🛠️ Tools & Technologies

- **Programming Language:** Python
- **Environment:** Jupyter Notebook
- **Concepts:** Loops, Control Statements, Functions, User Input, Random Module

## 📚 Assignment Tasks

### Task 1: While Loop & Control Statements – Number Guessing Game

**Problem Statement:**

Develop a number guessing game where the program generates a random number between 1 and 10. The user gets a maximum of three valid attempts to guess the correct number.

**Implementation:**

1. Import the `random` module.
2. Generate a random number using `random.randint(1, 10)`.
3. Set the maximum number of attempts to 3.
4. Ask the user to guess the secret number.
5. Display feedback based on the user's guess.
6. End the game when the user guesses correctly or runs out of attempts.

**Control Statements Used:**

| Statement | Purpose |
|---|---|
| `while` | Repeats the guessing process |
| `continue` | Skips the current iteration if the guess is outside the valid range |
| `break` | Exits the loop when the correct number is guessed |
| `else` | Displays a message when the loop finishes without a correct guess |

**Expected Output:**

- Too low – Try again.
- Too high – Try again.
- Out of range – Enter a number between 1 and 10.
- Correct guess – Congratulations!
- Attempts exhausted – Better luck next time!

### Task 2: For Loop – Multiplication Table Generator

**Problem Statement:**

Create a Python program that generates a multiplication table from 1 to 10 for a number entered by the user.

**Implementation:**

1. Get a number from the user.
2. Use a `for` loop to iterate from 1 to 10.
3. Use the `range()` function to control the iteration.
4. Calculate the multiplication result in each iteration.
5. Display the multiplication table.

**Python Concepts Used:**

- `for` loop
- `range()` function
- User input
- Arithmetic operators
- Formatted output using f-strings

**Expected Output:**

```text
Enter the number for which you want the multiplication table: 5

5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50
```

### Task 3: Functions – BMI Calculator

**Problem Statement:**

Develop a BMI calculator using a Python function that calculates Body Mass Index based on the user's weight and height.

**Formula:**

BMI = Weight (kg) / Height (m)²

**Implementation:**

1. Define a function named `calculate_bmi(weight, height)`.
2. Accept weight in kilograms and height in meters.
3. Calculate BMI using the given formula.
4. Return the calculated BMI.
5. Display the result rounded to two decimal places.

**Python Concepts Used:**

- Function definition using `def`
- Function parameters and arguments
- Return statement
- Arithmetic operations
- User input
- Output formatting

**Expected Output:**

```text
Enter your weight in kg: 58
Enter your height in meters: 1.62

Your BMI is: 22.10
```

## 📂 Repository Structure

```text
Python-Assignment-3/
│
├── Python_Assignment_3.ipynb
└── README.md
```

## 📖 Key Learning Outcomes

Through this assignment, I practiced:

- Implementing `while` and `for` loops.
- Understanding loop control using `break`, `continue`, and `else`.
- Generating random numbers using Python's `random` module.
- Creating multiplication tables using loops.
- Defining functions with parameters and return values.
- Applying mathematical formulas through Python functions.
- Improving logical thinking and problem-solving skills.

## 🚀 Conclusion

This assignment helped me strengthen my understanding of Python loops, control statements, and functions through practical exercises.

These programming fundamentals are important for developing efficient Python scripts and building a foundation for data manipulation and analysis.

## 👨‍💻 About Me

I am an **Aspiring Data Analyst** developing my technical knowledge through hands-on assignments and practical projects.

### Skills I am Developing

- Python
- SQL & MySQL
- Microsoft Excel
- Power BI

I am continuously learning and building projects to strengthen my analytical and technical skills while developing my GitHub portfolio.
