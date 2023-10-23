# Method Parameters

Methods can have parameters, which they can use in their code.

The parameters are defined in parentheses and can be used like variables in the method.

For example, let's add a name string parameter to our Welcome() function:
```csharp
static void Welcome(string name)
{
 Console.WriteLine("Welcome, " + name);
}
```

- The method above takes a string called name as its parameter, which is used in the method.

### Now, when calling the method, we need to pass it a value for the name parameter inside the parentheses:

```csharp
static void Main(string[] args)
{
    Welcome("John");
    Welcome("Tom");
}
static void Welcome(string name) 
{
    Console.WriteLine("Welcome " + name);
}
```
This way, we can call our method with different parameters and generate different results based on them.

- The values passed as parameters are called arguments.

## Multiple Parameters

Methods can take multiple parameters. For that, we simply need to separate them using commas, for example:
```csharp
static void Welcome(string name, int age) 
{
    Console.WriteLine("Welcome " + name);
    Console.WriteLine("You age: " + age);
}
```
Now, our Welcome method takes a string and an integer as its parameters.

### Now, when calling the function, we need to provide all the parameters:

```csharp
static void Main(string[] args)
{
    Welcome("John", 25);
    Welcome("Tom", 36);
}
static void Welcome(string name, int age) 
{
    Console.WriteLine("Welcome " + name);
    Console.WriteLine("You age: " + age);
}
```
- Note that the arguments need to match the parameters and must be passed in the same order.
### Task
Fill in the blanks to define a method that takes two integers and outputs their sum.

Then call it in Main for the arguments x and y.
```csharp
static void Main(string[] args)
{
    int x = 8;
    int y = 17;
    
Sum(x,y);
}
static void Sum(int a, int b) 
{
    Console.WriteLine(a+b);
}
```

### Method parameters are really handy! They allow our method to work with different values and produce results.

For example, we can create a method to calculate a given percentage of a number and output it:
```csharp
static void Perc(double num, int percentage)
{
    double res = num*percentage/100;
    Console.WriteLine(res);
}
```

### Again, let's remember our discount case - if the total amount is equal to or above 1500 it will be discounted by 15%.

So as to not write the same code multiple times, we can just create a function that will perform the same calculation, then call it on each customer.

Here it is 👇:

```csharp
static void Main(string[] args)
{
    Discount("Tom", 1700);
    Discount("Bob", 1300);
}
static void Discount(string name, double purchase)
{
    if(purchase>=1500)
    {
        purchase*=0.85;
    }

    Console.WriteLine($"Customer: {name}");
    Console.WriteLine($"Total: {purchase}");
}
```

## Project

Feet to Inches Converter:

You need to make a function that converts a foot value to inches.

1 foot has 12 inches.

The given code takes the foot value as input and passes it to the Converter method.

Task:

Define a Converter method that takes the foot value as an argument and outputs the inches value.

Input Example⬅️: 8

Output Example➡️: 96
```csharp
using System;

public class Program
{
    static void Main(string[] args)
    {
        double foot = Convert.ToDouble(Console.ReadLine());
        Converter(foot);
    }

    //your code goes here
    static void Converter(double foot) //Before, it was just *static void Converter* without the (double foot)
    {
        double inches = foot * 12; // 1 foot equals 12 inches //was empty before
        Console.WriteLine(inches); // was empty before
    }
    
}
```