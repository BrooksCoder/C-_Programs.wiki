# 📝 Cheat Sheet – System.Console & Variables in C#
# 📌 The System.Console Class

Namespace: System

Type: Static class (all members are accessible without creating an object).

Purpose: Provides properties and methods for performing Input/Output operations in Console Applications.

Library: Part of the Base Class Library (BCL).

# 🔹 Members of Console Class
**## void Write(value)**

Displays a value in the Console window.

Does not move to the next line.

# void WriteLine(value)

Displays a value in the Console window.

Moves the cursor to the next line after printing.

void ReadKey()

Waits until the user presses a key.

Keeps the console window open until a key is pressed.

void Clear()

Clears (empties) the Console window.

After clearing, new output can be displayed using Write() or WriteLine().

string ReadLine()

Reads input from the user (keyboard).

Always returns the value as a string.

Even numeric input is treated as a string.

📌 What is a Variable?

A Variable is a named memory location in RAM used to store a specific type of value during program execution.

✅ Key Points

Stored in the Stack.

For every method call, a new Stack frame is created.

The value of a variable can be changed multiple times.

Must be declared before use.

Must be initialized before reading its value.

A variable’s data type is fixed once declared.

Stack memory (and its variables) is deleted automatically at the end of method execution.