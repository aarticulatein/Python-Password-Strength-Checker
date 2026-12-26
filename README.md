# Python Password Strength Checker

## Project Overview

A Python-based application that evaluates password strength against predefined validation criteria. It checks password length, character types, and special characters, then provides feedback based on the validation results.

## Features

- Validates minimum password length (8 characters).
- Checks for numeric digits.
- Identifies uppercase and lowercase letters.
- Validates the presence of special characters.
- Provides password strength feedback.
- Supports multiple password checks in a single session.
- Allows users to exit the application using the `exit` command.

## Technologies Used

- Python 3
- Regular Expressions (`re` module)

## Python Concepts Applied

- Functions and modular programming
- Conditional statements
- While loops
- String methods
- Generator expressions
- Built-in functions (`any()`)
- Regular expressions
- User input and validation

## Project Structure

```text
Python-Password-Strength-Checker/
│
├── password_checker.py
└── README.md
```

## Password Validation Criteria

| Criteria | Validation |
|---|---|
| Length | Minimum 8 characters |
| Numeric character | At least one digit |
| Uppercase character | At least one uppercase letter |
| Lowercase character | At least one lowercase letter |
| Special character | At least one special character |

## How to Run

Clone the repository:

```bash
git clone https://github.com/aarticulatein/Python-Password-Strength-Checker.git
```

Navigate to the project directory:

```bash
cd Python-Password-Strength-Checker
```

Run the application:

```bash
python password_checker.py
```

Enter a password when prompted. Type `exit` to terminate the application.

## Future Enhancements

- Implement a password scoring mechanism.
- Identify commonly used passwords.
- Integrate secure password generation.
- Add automated testing.

## Project Objective

To implement password validation logic in Python using functions, conditional statements, loops, string operations, and regular expressions.
