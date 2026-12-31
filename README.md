# 🧮 Python Calculator

## 📌 Project Description
This is a simple calculator application developed using Python. It performs basic mathematical operations such as addition, subtraction, multiplication, and division. The program takes two numbers from the user and displays the calculated result based on the selected operation.

## 🚀 Features
- Addition (+)
- Subtraction (-)
- Multiplication (*)
- Division (/)
- User-friendly menu
- Handles division by zero
- Simple and easy-to-use interface

## 🛠️ Technologies Used
- Python 3
- Conditional Statements
- User Input and Output

## 💻 Source Code

```python
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))

print("1. Addition")
print("2. Subtraction")
print("3. Multiplication")
print("4. Division")

choice = input("Enter choice: ")

if choice == "1":
    print("Result:", num1 + num2)
elif choice == "2":
    print("Result:", num1 - num2)
elif choice == "3":
    print("Result:", num1 * num2)
elif choice == "4":
    if num2 != 0:
        print("Result:", num1 / num2)
    else:
        print("Cannot divide by zero")
else:
    print("Invalid choice")
```

## ⚙️ Installation and Execution

**Step 1:** Install Python 3 on your computer.

**Step 2:** Clone this repository.

```bash
git clone https://github.com/your-username/python-calculator.git
```

**Step 3:** Navigate to the project folder.

```bash
cd python-calculator
```

**Step 4:** Run the Python program.

```bash
python calculator.py
```

## 📷 Sample Output

```text
Enter first number: 20
Enter second number: 10

1. Addition
2. Subtraction
3. Multiplication
4. Division

Enter choice: 1
Result: 30.0
```

## 🎯 Learning Outcomes
- Understanding Python basics
- Working with user inputs
- Using conditional statements
- Performing arithmetic operations
- Handling division by zero

## 👩‍💻 Author
Your Name

## 📜 License
This project is created for educational and learning purposes.
