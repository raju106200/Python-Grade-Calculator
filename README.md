# Python-Grade-Calculator
A simple Python Grade Calculator that takes student marks as input and assigns grades (EX, A, B, C, D, or Fail) using if-elif-else conditional statements.
# Python Grade Calculator 🎓

## 📌 Description
This is a beginner-friendly Python program that calculates a student's grade based on their marks using conditional statements.

The program accepts marks from the user and assigns a grade according to the following conditions.

## 💻 Python Concepts Used
- User Input (`input()`)
- Type Conversion (`int()`)
- If Statement
- Elif Statement
- Else Statement
- Conditional Operators
- Decision Making

## 📊 Grading System

| Marks | Grade |
|---|---|
| 90–100 | EX |
| 80–89 | A |
| 70–79 | B |
| 60–69 | C |
| 50–59 | D |
| Below 50 | Fail |

## 🚀 Python Code

```python
marks = int(input("Enter your marks: "))

if marks <= 100 and marks >= 90:
    grade = "EX"
elif marks < 90 and marks >= 80:
    grade = "A"
elif marks < 80 and marks >= 70:
    grade = "B"
elif marks < 70 and marks >= 60:
    grade = "C"
elif marks < 60 and marks >= 50:
    grade = "D"
else:
    grade = "Fail"

print("Your Grade is:", grade)
```

## ▶️ Example Output

```text
Enter your marks: 95
Your Grade is: EX
```

```text
Enter your marks: 75
Your Grade is: B
```

```text
Enter your marks: 35
Your Grade is: Fail
```

## 🎯 Learning Outcome
Understanding how to use if, elif, and else statements to implement decision-making logic in Python.

## 👨‍💻 Author
Raju Jadhav

---
⭐ If you find this project helpful, give it a star!
