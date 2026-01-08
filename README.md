# Calculator (Python)

A console-based calculator that performs addition, subtraction, multiplication, and division. Supports continuous calculations using the previous result and displays an ASCII logo using the `art` module.

---

## Features

* Basic arithmetic: `+`, `-`, `*`, `/`
* Continuous calculations with accumulated results
* Recursive restart for new calculations
* ASCII logo display

---

## Python Concepts Used

* **Functions** – Separate functions for each operation (`add`, `subtract`, `multiply`, `divide`)
* **Dictionaries** – Map operation symbols to functions for dynamic calling
* **First-class functions** – Store and call functions from a dictionary
* **Loops** – `while` loop for continuous calculations, `for` loop to show operations
* **Conditionals** – Control flow with `if / else`
* **Recursion** – `calculator()` calls itself to restart a new calculation
* **User input & type casting** – `input()` and `float()` for numbers
* **Modules** – `art` for ASCII logo display

---


## Example

```
What is the first number?: 10
Pick an operation: *
What is the next number?: 5
10 * 5 = 50
Type 'y' to continue calculating with 50, or 'n' for new calculation: n
```

