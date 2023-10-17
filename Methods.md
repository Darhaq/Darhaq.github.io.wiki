## Method

### You can define your own methods to perform your desired tasks.

Here is an example:
```csharp
static void Welcome() 
{
    Console.WriteLine("Welcome");
    Console.WriteLine("I am a method");
    Console.WriteLine("End of method");
}
```
The code above declares a method called Welcome, which prints 3 lines of text.


- Note that the name of the method is followed by parentheses (). The statements of the method are inside curly braces.


### Let's look at the code again 👇:
```csharp
static void Welcome() 
{
    Console.WriteLine("Welcome");
    Console.WriteLine("I am a method");
    Console.WriteLine("End of method");
}
```

The static is needed to be able to use the method in Main. You will learn about the static keyword in more advanced lessons.

void means that this method does not have a return value. You will learn more about return values later in this module.

Welcome is the name of the method.


- In C#, it's good practice to start with an uppercase letter when naming methods, as it makes the code easier to read.

## Calling a Method
### After defining the method, we can use it in our program by "calling" it.

To call a method, type its name followed by a set of parentheses.

For example:

```csharp
static void Main(string[] args)
{
    Welcome();
}
```

-  As the Main method is the entry point of the program, we call our method inside its scope.


### You can call a method as many times as necessary.

Example:

```csharp
static void Main(string[] args)
{
    Welcome();
    //same code
    Welcome();
    Welcome();
}
static void Welcome() 
{
    Console.WriteLine("Welcome");
    Console.WriteLine("I am a method");
    Console.WriteLine("End of method");
}
```

## Project

Welcome, Sololearner!

We have a method that outputs Welcome, user! as it is called.

Task

We want to make it more personalized, so redesign the given method so that it will take the given input as the name of the user and output the welcome message with it.

Input Example⬅️: Tommy

Output Example➡️: Welcome, Tommy!

- Don't forget to call the function in Main.
```csharp
using System;

public class Program
{
    static void Main(string[] args)
    {
        //call the method
        string name = Console.ReadLine();
        
        Welcome(name);

    }

    static void Welcome(string name)
    {
        //redesign the method
        Console.WriteLine($"Welcome, {name}!"); //Before the edit, it was Console.WriteLine("Welcome, user!");
    }
}
```