# Python Day Name Finder using Match-Case

## 📌 Overview

This project demonstrates the use of Python's **`match-case`** statement (introduced in Python 3.10) to determine the name of a day based on a user-entered number.

The program accepts a number between **1 and 7** and displays the corresponding day of the week. If the entered number is outside the valid range, an appropriate error message is shown.

This project is ideal for beginners learning Python's structural pattern matching.

---

## 🚀 Features

* Accepts a day number from the user
* Displays the corresponding day of the week
* Uses Python's `match-case` statement
* Handles invalid inputs gracefully
* Beginner-friendly implementation

---

## 🛠️ Technologies Used

* Python 3.10 or later

---

## 📂 Project Structure

```text
├── day_name_match_case.py
└── README.md
```

---

## 💻 Source Code

```python
day = int(input("Enter the day number (1-7): "))

match day:
    case 1:
        print("Monday")
    case 2:
        print("Tuesday")
    case 3:
        print("Wednesday")
    case 4:
        print("Thursday")
    case 5:
        print("Friday")
    case 6:
        print("Saturday")
    case 7:
        print("Sunday")
    case _:
        print("Invalid day number.")
```

---

## ▶️ How to Run

### Clone the Repository

```bash
git clone https://github.com/your-username/python-day-name-match-case.git
cd python-day-name-match-case
```

### Run the Program

```bash
python day_name_match_case.py
```

---

## 📋 Sample Output

### Example 1

```text
Enter the day number (1-7): 1
Monday
```

### Example 2

```text
Enter the day number (1-7): 5
Friday
```

### Example 3

```text
Enter the day number (1-7): 8
Invalid day number.
```

---

## 🧠 Concepts Covered

* User Input
* `match-case` Statement
* Structural Pattern Matching
* Conditional Logic
* Default Case (`case _`)
* Input Validation

---

## 🔍 How It Works

1. The user enters a number between **1 and 7**.
2. The `match` statement compares the input with each `case`.
3. If a match is found, the corresponding day is displayed.
4. If no match exists, the default case (`case _`) executes.

---

## 📌 Why Use `match-case`?

The `match-case` statement offers a cleaner and more readable alternative to multiple `if-elif-else` statements when handling many possible values.

Example:

```python
match value:
    case 1:
        ...
    case 2:
        ...
    case _:
        ...
```

---

## ⚠️ Requirements

* Python **3.10** or newer is required because the `match-case` statement is not available in earlier versions.

Check your Python version:

```bash
python --version
```

---

## 🔮 Future Improvements

* Accept day names and return day numbers
* Display weekend or weekday information
* Support multiple languages
* Add exception handling for invalid (non-numeric) input
* Create a menu-driven calendar application

---

## 🎯 Learning Outcomes

After completing this project, you will understand:

* How to use the `match-case` statement
* How structural pattern matching works in Python
* How to replace multiple `if-elif-else` conditions
* How to validate user input

---

## 👨‍💻 Author

**Pranay Jadhao**

Electronics & Telecommunication Engineer

Aspiring Software Engineer | Python | SQL | Data Analytics

---

## 📄 License

This project is open-source and available for educational and learning purposes.

<img width="601" height="749" alt="image" src="https://github.com/user-attachments/assets/5d370062-c9a8-4204-a8ce-132c5b566ce7" />
