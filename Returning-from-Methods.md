# Return Types

The methods we have seen so far output their result.

In some cases we do not need to output the result, but need to assign it to a variable, to work with it in our program.

In these cases, we need our method to return the result value.

## The Return Type

### Consider a method from our previous lesson, that was used to output a percentage of the given value:
```csharp
static void Perc(double num, int percentage)
{
    double res = num*percentage/100;
    Console.WriteLine(res);
}
```
The void keyword in the definition specifies that the method does not return any value.

### Here is the same function definition, specifying the return type to be a double:
```csharp
static double Perc(double num, int percentage)
{
    ....
}
```
This means that our Perc method will return a value of type double.

## Returning a Value
### Now, we can return our result using the return keyword:
```csharp
static double Perc(double num, int percentage)
{
    double res = num*percentage/100;
    return res;
}
```
The return keyword stops the method from executing. If there are any statements after, they won't run.

This also means that a method can have only one return keyword.

### After we have created our method that returns a value, we can call it in our code and assign the result to a variable:
```csharp
double result = Perc(640,24);

Console.WriteLine($"Result is: {result}");
```

- Returning is useful when you don't need to print the result of the method, but need to use it in your code. For example, a bank account's Withdraw() method could return the remaining balance of the account.

### Task

Fill in the blanks to create a method that takes two integers and returns their sum. Then, call it in Main.
```csharp
static int Sum(int x, int y)
{
    int res = x+y;
    return res;
}
static void Main(string[] args)
{
    int a = 45;
    int b = 11;
    int result = Sum(a,b);
}
```

## Project

### Area Of a Rectangle
We need to calculate the area of a given rectangle.

The given program takes the width and length as input.

Task

Fix and complete the Area method, which takes the length and width as arguments, to calculate and return the area.

Then call the method for the given inputs.

Example Input

7

4

Example Output

28

- To find the area of a rectangle, multiply the length by the width.

Before:
```csharp
using System;

public class Program
{
    static void Main(string[] args)
    {
        int width = Convert.ToInt32(Console.ReadLine());
        int length = Convert.ToInt32(Console.ReadLine());

        //output the result
        
    }


    //fix the method
    static void Area()
    {
        
    }
}
```
After edit:
```csharp
using System;

public class Program
{
    static void Main(string[] args)
    {
        int width = Convert.ToInt32(Console.ReadLine());
        int length = Convert.ToInt32(Console.ReadLine());

        //Call the Area method and output the result
        int area = Area(width, length);
        Console.WriteLine(area);
        
    }


    //fix and complete the Area method
    static int Area(int width, int length)
    {
        // Calculate and return the area of the rectangle
        return width * length;
    }
}
```