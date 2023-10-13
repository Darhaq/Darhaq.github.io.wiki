# For loops
## For loop that counts up to 5
```csharp
for(int i = 1; i <= 5; i++)
{
    Console.WriteLine(i);
}
```
## For loop that says/spells name normally
```csharp
string name = "Darab";

for(int i = 0; i < name.Length; i++)
{
    char c = name[i];
    Console.WriteLine(c);
}
```

## For loop that says/spells name backwards
```csharp
string text = "Darab";

for(int i = text.Length - 1; i >= 0; i--)
{
    Console.WriteLine(text[i]);
}
```

# While loops
A while loop statement repeatedly executes a target statement as long as a given condition is true.

Example 👇:

```csharp
int x = 5;

while(x>0)
{
    Console.WriteLine(x);
    x--;
}
```
The while loops check for the condition x > 0. If it evaluates to true, it executes the statements within its body. Then it checks for the statement again and repeats.

- The code above will output the numbers 3 to 1, and then stop, as the condition will become false, after x reaches 0.

The line x--; is important, as without it the condition would never become false and the loop would run forever. 

Each time the loop runs, 1 is subtracted from x.

## While loops continued
You can perform calculations and other operations in loops.

For example, let's calculate the sum of the numbers from 1 to 100 and output it:

```csharp
int sum = 0;
int num = 100;

while(num>=0)
{
    sum+=num;
    num--;
}

Console.WriteLine(sum);
```
We add the value of num to sum each time the loop runs, and then decrease the num value by 1.

At the end of the loop, sum holds the result of our calculation.

- Notice that the last Console.WriteLine statement is out of the while scope.

# Do while loops
The do while loop is a variant of the while loop but with one important difference.

This loop will execute the code block once, before checking if the condition is true, and then it will repeat the loop as long as the condition is true. This means that do while is guaranteed to run at least once, even with a false condition.

For example:

```csharp
int i = 5;

do
{
    Console.WriteLine(i);
    i++;
} while (i < 5);
```
- The condition is tested after the first iteration, that's why the code inside it is executed once. The while loop with the same conditions will not output anything in this case.

## In Conclusion
Both for and while can be used to accomplish the same task.

The for loop is usually used when the number of times we need to run the loop is known.

The while loop is used when the condition of the loop is more complex and the number of times it runs is based on the expression in the loop. 

## Project Sum
Your math teacher asked you to calculate the sum of the numbers 1 to N, where N is a given number.

The given program takes a number as input.

Task

Write code to output the sum of the numbers from 1 to that number, inclusive.

Input Example⬅️: 10

Output Example➡️: 55

- The sum of the numbers 1 to 10 is 55.

```csharp
using System;

public class Program
{
    static void Main(string[] args)
    {
        int num = Convert.ToInt32(Console.ReadLine());

        //your code goes here
        int sum = 0;

        while(num>=0)
        {
            sum+=num;
            num--;
        }

        Console.WriteLine(sum);
        
    }
}
```