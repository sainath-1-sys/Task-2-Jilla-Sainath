# 💰 Expense Tracker using Python

A simple command-line Expense Tracker application built with Python. This project helps users record their daily expenses, view expense history, and calculate total spending. Expense data is stored in a CSV file for easy access and persistence.

## 🚀 Features

* Add new expenses
* View all recorded expenses
* Calculate total expenses
* Store data in a CSV file
* Simple menu-driven interface
* Automatic CSV file creation

## 📂 Project Structure

```text
ExpenseTracker/
│
├── expense_tracker.py
├── expenses.csv
└── README.md
```

## 🛠️ Technologies Used

* Python 3
* CSV Module
* OS Module

## 📋 CSV File Format

The application stores expenses in a file named `expenses.csv`.

Example:

```csv
Date,Category,Amount,Description
2025-07-20,Food,250,Lunch
2025-07-21,Transport,100,Bus Ticket
```

## ▶️ How to Run

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/expense-tracker.git
```

### Step 2: Navigate to the Project Folder

```bash
cd expense-tracker
```

### Step 3: Run the Program

```bash
python expense_tracker.py
```

## 📖 Usage

When the application starts, the following menu is displayed:

```text
===== Expense Tracker =====
1. Add Expense
2. View Expenses
3. Total Expenses
4. Exit
```

### 1. Add Expense

Enter:

* Date (YYYY-MM-DD)
* Category
* Amount
* Description

Example:

```text
Enter date (YYYY-MM-DD): 2025-07-20
Enter category: Food
Enter amount: 250
Enter description: Lunch
Expense added successfully!
```

### 2. View Expenses

Displays all stored expenses in a tabular format.

Example:

```text
Date         Category        Amount     Description
2025-07-20   Food            250.0      Lunch
2025-07-21   Transport       100.0      Bus Ticket
```

### 3. Total Expenses

Calculates and displays the total amount spent.

Example:

```text
Total Expenses: ₹350.00
```

### 4. Exit

Closes the application.

## 💡 Sample Output

```text
===== Expense Tracker =====
1. Add Expense
2. View Expenses
3. Total Expenses
4. Exit

Enter your choice: 1

Enter date (YYYY-MM-DD): 2025-07-20
Enter category: Food
Enter amount: 250
Enter description: Lunch

Expense added successfully!
```

## 🔮 Future Enhancements

* Search expenses by category
* Filter expenses by date
* Monthly expense reports
* Expense visualization using charts
* Export reports to PDF
* Budget tracking and alerts
* GUI version using Tkinter

## 🎯 Learning Outcomes

This project demonstrates:

* File Handling in Python
* CSV Data Management
* Functions
* Loops and Conditional Statements
* User Input Handling
* Basic Data Persistence

## 👨‍💻 Author

Created as a Python beginner project to practice file handling and data management concepts.

## 📜 License

This project is open-source and available for educational and personal use.
