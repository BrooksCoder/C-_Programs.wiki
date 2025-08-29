# Section 2: C# Language Basics

---

## Lecture 1: Installing Visual Studio

### Introduction
Visual Studio is the professional Integrated Development Environment (IDE) that you'll use for C# development. Think of it as your complete workshop, containing not just a text editor, but all the specialized tools you need to build, debug, and manage your applications efficiently.

### How it Works & Best Practices
When you install Visual Studio, you select **Workloads**, which are bundles of tools for specific development types.  
The **".NET desktop development" workload** is essential for our purposes, as it includes the C# compiler, the .NET Framework, and project templates.

### Interview Perspective
> If an interviewer asks about your favorite Visual Studio features, highlight the **Debugger** and **IntelliSense**.

- **Debugger**: Primary troubleshooting tool; set breakpoints, step through code, inspect variables.  
- **IntelliSense**: Intelligent code completion, error detection, feature discovery.  

---

## Lecture 2: Creating Your First C# Application

### Introduction
The "Hello, World!" application is the fundamental first step. It ensures your environment is set up correctly and introduces the structure of a C# program.  
Select **Console App (.NET Framework)** when creating the project.

### Example Code
```csharp
namespace HelloWorld
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello, World!");
        }
    }
}
namespace: Organizer for your code (like a folder).

class Program: Container for methods and data.

static void Main(string[] args): Entry point for execution.

Interview Perspective

Explain this line: static void Main(string[] args)

static: Method is called on the class itself, not an object.

void: No return value.

Main: Conventional entry point name.

string[] args: Array of command-line arguments.

Lecture 3: The System.Console Class
Introduction

The Console class is your primary tool for interacting with the console window.

Common Methods

Console.WriteLine(string value) → Prints text with newline.

Console.Write(string value) → Prints text without newline.

Console.ReadLine() → Reads a line of input (returns string).

Console.ReadKey() → Waits for single keypress.

Console.Clear() → Clears the console.

Interview Perspective

Write vs WriteLine → WriteLine moves to a new line; Write does not.

Input Handling → Console.ReadLine() returns string; must convert (e.g., int.Parse()).

Lecture 4: Variables
Introduction

A variable is a named placeholder in memory for values your program manipulates.

Scope & Memory

Local primitive variables → stored on stack.

Lifetime = limited to its scope { ... }.

Best Practices & Interview Perspective

Use camelCase for local variables (userAge, firstName).

Scope question: A variable declared inside an if block cannot be used in the else block.

Lecture 5: Primitive Types
Introduction

Primitive types are the building blocks of data. C# is statically typed, so every variable needs a declared type.

Integer Types

sbyte → 8-bit signed (-128 to 127).

byte → 8-bit unsigned (0 to 255).

short → 16-bit signed.

ushort → 16-bit unsigned.

int → 32-bit signed (default).

uint → 32-bit unsigned.

long → 64-bit signed (L suffix).

ulong → 64-bit unsigned.

Floating-Point Types

float → 32-bit single precision (suffix F).

double → 64-bit double precision (default).

decimal → 128-bit high precision (suffix M, used in financial calculations).

Other Types

char → Single Unicode character ('A').

bool → True/False.

Lecture 6: Operators
Arithmetic Operators

int sum = 10 + 5;   // 15
int diff = 10 - 5;  // 5
int prod = 10 * 5;  // 50
int result = 10 / 4; // 2 (integer division)
double div = 10.0 / 4; // 2.5
int remainder = 10 % 3; // 1


Assignment Operators

= simple assignment

+=, -=, *=, /=, %= compound assignment

Comparison Operators

==, !=, >, <, >=, <= → return bool.

Logical Operators

&& AND, || OR, ! NOT.

Ternary Operator
string message = (score >= 50) ? "Pass" : "Fail";
Interview Perspective

Literals: Hex (0x2A), Binary (0b00101010).

Casting:

Implicit (safe): int i = 100; double d = i;

Explicit (unsafe): double d = 9.78; int i = (int)d; 

Lecture 7: if and its Forms
Simple if
int currentStock = 12;
if (currentStock < 10)
{
    Console.WriteLine("Warning: Stock is low. Time to re-order.");
}

if-else
int userAge = 17;
if (userAge >= 18)
    Console.WriteLine("Access granted.");
else
    Console.WriteLine("Access denied.");

if-else if Ladder
double score = 85.5;
if (score >= 90) Console.WriteLine("Grade: A");
else if (score >= 80) Console.WriteLine("Grade: B");
else if (score >= 70) Console.WriteLine("Grade: C");
else Console.WriteLine("Grade: F");

Nested if
bool hasTicket = true;
bool isVip = false;
if (hasTicket)
{
    Console.WriteLine("Welcome!");
    if (isVip)
        Console.WriteLine("Enjoy VIP lounge.");
}
else
    Console.WriteLine("You need a ticket.");

Lecture 8: switch-case
string userRole = "admin";
switch (userRole.ToLower())
{
    case "admin":
        Console.WriteLine("You have full access.");
        break;
    case "editor":
        Console.WriteLine("You can create and edit content.");
        break;
    case "viewer":
        Console.WriteLine("You can only view content.");
        break;
    default:
        Console.WriteLine("Unknown role.");
        break;
}

Lecture 9: while Loop
int ticketsLeft = 5;
while (ticketsLeft > 0)
{
    Console.WriteLine($"Selling... {ticketsLeft} left.");
    ticketsLeft--;
}

string command = "";
while (command != "quit")
{
    Console.Write("Enter command: ");
    command = Console.ReadLine();
}

Lecture 10: do-while Loop
int age;
do
{
    Console.Write("Enter your age: ");
    age = int.Parse(Console.ReadLine());
} while (age < 18);
Console.WriteLine("Age validated.");

Lecture 11: for Loop
string[] shoppingList = { "Apples", "Bananas", "Carrots" };
for (int i = 0; i < shoppingList.Length; i++)
    Console.WriteLine($"Item {i + 1}: {shoppingList[i]}");

for (int i = 10; i > 0; i--)
    Console.WriteLine($"{i}...");
Console.WriteLine("Liftoff!");

Lecture 12: break and continue
for (int i = 1; i <= 100; i++)
{
    if (i < 20) continue;
    if (i % 7 == 0)
    {
        Console.WriteLine($"Found: {i}");
        break;
    }
}

Lecture 13: Nested for Loops
for (int i = 1; i <= 5; i++)
{
    for (int j = 1; j <= 5; j++)
    {
        Console.Write($"{i * j}\t");
    }
    Console.WriteLine();
}

Lecture 14: goto

⚠️ goto allows unconditional jumps but is discouraged.
It creates spaghetti code and reduces readability.

Interviewers expect you to know it exists but recommend structured control flow instead.

Lecture 15: Pattern Printing using Nested Loops
Right-Angled Triangle
int size = 5;
for (int row = 1; row <= size; row++)
{
    for (int col = 1; col <= row; col++)
        Console.Write("*");
    Console.WriteLine();
}

Inverted Right-Angled Triangle
int size = 5;
for (int row = size; row >= 1; row--)
{
    for (int col = 1; col <= row; col++)
        Console.Write("*");
    Console.WriteLine();
}

Pyramid
int size = 5;
for (int row = 1; row <= size; row++)
{
    for (int space = 1; space <= size - row; space++)
        Console.Write(" ");
    for (int star = 1; star <= (2 * row) - 1; star++)
        Console.Write("*");
    Console.WriteLine();
}


---

✅ This is **directly paste-ready** for your **GitHub Wiki**.  
- GitHub will automatically render headings, formatting, and highlight the `csharp` code.  
- Looks professional and structured like a course.  

---


---

✅ This is **directly paste-ready** for your **GitHub Wiki**.  
- GitHub will automatically render headings, formatting, and highlight the `csharp` code.  
- Looks professional and structured like a course.  

---

Do you want me to split this into **separate Markdown pages (Lecture-1.md, Lecture-2.md, etc.)** so your Wiki sidebar shows each lecture as a clickable link?
