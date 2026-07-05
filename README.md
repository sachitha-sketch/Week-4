# Personal Finance Tracker

A complete command-line Personal Finance Tracker built entirely with the Python Standard Library.

## Features

### Expense Management

- Add Expense
- View Expenses
- Delete Expense
- Search by Category
- Search by Description
- Search by Month

### Reports

- Monthly Report
- Category Report
- Statistics
- Monthly Trend
- ASCII Bar Chart

### Budget Management

- Set Monthly Budget
- View Budget
- Remaining Budget
- Budget Usage Percentage
- Budget Exceeded Warning

### Backup & Restore

- Create timestamped backups
- Restore previous backups

### CSV Export

- Export all expenses to CSV

---

# Project Structure

```
finance_tracker/
│
├── main.py
├── expenses.py
├── reports.py
├── budget.py
├── file_handler.py
├── README.md
├── .gitignore
│
├── data/
│   ├── expenses.json
│   ├── budget.json
│   └── backup/
│
└── exports/
```

---

# Requirements

- Python 3.10+
- No external libraries
- Uses only the Python Standard Library

---

# Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/finance_tracker.git
```

Move into the project directory:

```bash
cd finance_tracker
```

---

# Running the Program

```bash
python main.py
```

---

# Main Menu

```
1. Add Expense
2. View Expenses
3. Delete Expense
4. Search by Category
5. Search by Description
6. Search by Month
7. Monthly Report
8. Category Report
9. Statistics
10. Monthly Trend
11. ASCII Bar Chart
12. Set Budget
13. View Budget
14. Backup Data
15. Restore Backup
16. Export CSV
0. Exit
```

---

# JSON Storage

Expenses are stored in:

```
data/expenses.json
```

Budget is stored in:

```
data/budget.json
```

---

# CSV Export

CSV files are exported into:

```
exports/
```

Example:

```
expenses_20260705_211500.csv
```

---

# Backup

Backups are automatically stored in:

```
data/backup/
```

Each backup is timestamped.

Example:

```
20260705_211530/
```

---

# Expense Format

```json
{
    "expense_id": "8abf90cd",
    "date": "2026-07-05",
    "amount": 150.0,
    "category": "Food",
    "description": "Lunch"
}
```

---

# Budget Format

```json
{
    "monthly_budget": 10000.0
}
```

---

# Technologies Used

- Python
- JSON
- CSV
- Object-Oriented Programming
- Modular Programming
- Exception Handling
- File Handling

---

# Project Modules

## expenses.py

Handles:

- Expense model
- CRUD operations
- Searching
- Statistics

---

## reports.py

Generates:

- Monthly Reports
- Category Reports
- Statistics
- Monthly Trends
- ASCII Charts

---

## budget.py

Handles:

- Monthly Budget
- Remaining Budget
- Budget Status
- Warning System

---

## file_handler.py

Handles:

- JSON Storage
- CSV Export
- Backup
- Restore
- Directory Management

---

## main.py

Provides the complete menu-driven interface.

---

# Future Improvements

- User authentication
- Password protection
- Multiple accounts
- Graphical User Interface (GUI)
- SQLite database support
- Data visualization

---

# License

This project is free to use for learning and educational purposes.
