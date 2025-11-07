# Level 00 – Hello Console 👋

## 🧾 Description
This is the very first project in my **C# Level-Up Challenge (0–100)**.  
The goal is to print a friendly message and today’s date to the console.

## 🧠 Skills / Prerequisites
- Basic understanding of how to create and run a console app  
- Familiarity with `Console.WriteLine()` and string interpolation  

## 🎯 Learning Outcomes
- Understand how the `Main()` entry point works  
- Gain comfort compiling and running a .NET console app  
- Establish version control habits using Git and GitHub branches  

## 🧩 Example Output
Hello, Phillip!
Today’s date is Thursday, November 6, 2025.
Welcome to Level 00 of the C# Level-Up Challenge!


---

### 📂 File
**Program.cs**
```csharp
using System;

class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Hello, Phillip!");
        Console.WriteLine($"Today's date is {DateTime.Now:dddd, MMMM d, yyyy}.");
        Console.WriteLine("Welcome to Level 00 of the C# Level-Up Challenge!");
    }
}
```