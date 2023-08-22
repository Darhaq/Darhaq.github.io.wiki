## Arrays 
C# provides numerous built-in classes to store and manipulate data.

One example of such a class is the Array class.

An array is a data structure that is used to store a collection of data. You can think of it as a collection of variables of the same type.

For example, consider a situation where you need to store 100 numbers. Rather than declare 100 different variables, you can just declare an array that stores 100 elements.

To declare an array, specify its element types with square brackets: 
```csharp
int[ ] myArray;
```
This statement declares an array of integers.

Since arrays are objects, we need to instantiate them with the new keyword:
```csharp
int[ ] myArray = new int[5];
```
This instantiates an array named myArray that holds 5 integers.

- Note the square brackets is used to define the number of elements the array should hold.

### Challenge
Fill in the blanks to instantiate an array of 42 elements of type double:
```csharp
double
[ ] a = new double[
42];
```
## Arrays Part 2
After creating the array, you can assign values to individual elements by using the index number: 
```csharp
int[ ] myArray = new int[5];
myArray[0] = 23;
```
This will assign the value 23 to the first element of the array.

- Arrays in C# are zero-indexed meaning the first member has index 0, the second has index 1, and so on.

## Arrays Part 3
We can provide initial values to the array when it is declared by using curly brackets:
```csharp
string[ ] names = new string[3] {"John", "Mary", "Jessica"};
double[ ] prices = new double[4] {3.6, 9.8, 6.4, 5.9};
```
We can omit (take away) the size declaration when the number of elements are provided in the curly braces:
```csharp
string[ ] names = new string[ ] {"John", "Mary", "Jessica"};
double[ ] prices = new double[ ] {3.6, 9.8, 6.4, 5.9};
```
We can even omit the "new" operator. The following statements are identical to the ones above:
```csharp
string[ ] names = {"John", "Mary", "Jessica"};
double[ ] prices = {3.6, 9.8, 6.4, 5.9};
```
- Array values should be provided in a comma separated list enclosed in {curly braces}.

### Challenge
Fill in the blanks to instantiate the array with initial values:
```csharp
int[ ] a = {1, 2, 3};
```

## Arrays Part 4
As mentioned, each element of an array has an index number.

For example, consider the following array:
```csharp
int[ ] b = {11, 45, 62, 70, 88};
```
The elements of b have the following indexes:

![image](https://github.com/Darhaq/Darhaq.github.io/assets/116630093/e2e6d80c-2852-4f22-864e-c0de680d3892)

To access individual array elements, place the element's index number in square brackets following the array name.
```csharp
Console.WriteLine(b[2]);

Console.WriteLine(b[3]);
```
- Remember that the first element has index 0.

### Challenge
A game machine has 5 games installed on it:
```csharp
string[] games = { "Alien Shooter", "Tic Tac Toe", "Snake", "Puzzle", "Football" }; 
```
Write a program to take N number as input and output the corresponding game with N index from the array.

If user enters an invalid number that is out of array range, the program should output "Invalid number".

Sample Input

3

Sample Output

Puzzle

Before edit:
```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace SoloLearn
{
    class Program
    {
        static void Main(string[] args)
        {
            string[] games = { "Alien Shooter", "Tic Tac Toe", "Snake", "Puzzle", "Football" };

            //your code goes here
            
        }
    }
}
```
After edit:
```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace SoloLearn
{
    class Program
    {
        static void Main(string[] args)
        {
            string[] games = { "Alien Shooter", "Tic Tac Toe", "Snake", "Puzzle", "Football" };

            //your code goes here
            int index = Convert.ToInt32(Console.ReadLine());

            if (index >= 0 && index < games.Length)
            {
                Console.WriteLine(games[index]);
            }
            else
            {
                Console.WriteLine("Invalid number");
            }
        }
    }
}
```
What is the value of x after these statements execute?
```csharp
int[ ] a = {4, 7, 2};

int x = a[0]+a[2];
```
It's 6 because an array always starts at 0 and counts up. So 4+2 = 6 which means the value of x = 6.