# Multidimensional Arrays 

An array can have multiple dimensions. A multidimensional array is declared as follows:
```csharp
type[, , … ,] arrayName = new type[size1, size2, …, sizeN];
```
For example, let's define a two-dimensional 3x4 integer array:
```csharp
int[ , ] x = new int[3,4];
```
Visualize this array as a table composed of 3 rows and 4 columns:

![image](https://github.com/Darhaq/Darhaq.github.io/assets/116630093/6b3bbb4f-ebe1-4dfa-8c1b-8829cc69b707)

- Array indexing starts from 0.

### We can initialize multidimensional arrays in the same way as single-dimensional arrays.

For example:
```csharp
int[ , ] someNums = { {2, 3}, {5, 6}, {4, 6} };
```
This will create an array with three rows and two columns. Nested curly brackets are used to define values for each row.

To access an element of the array, provide both indexes. For example someNums[2, 0] will return the value 4, as it accesses the first column of the third row.

Let's create a program that will display the values of the array in the form of a table.

```csharp
for (int k = 0; k < 3; k++) {
  for (int j = 0; j < 2; j++) {
    Console.Write(someNums[k, j]+" ");
  }
  Console.WriteLine();
}
```
We have used two nested for loops, one to iterate through the rows and one through the columns.

The Console.WriteLine(); statement moves the output to a new line after one row is printed.

- Arrays can have any number of dimensions, but keep in mind that arrays with more than three dimensions are harder to manage.

### Practice
Before: 

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace SoloLearn
{
    class Program
    {
        static void Main(string[] args)
        {
            int[,] num = { { 1, 2, 3 }, { 4, 5, 6 }, { 7, 8, 9 } };

            //your code goes here
            
        }
    }
}
```
After:
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace SoloLearn
{
    class Program
    {
        static void Main(string[] args)
        {
            int[,] num = { { 1, 2, 3 }, { 4, 5, 6 }, { 7, 8, 9 } };

            //your code goes here
            for (int k = 0; k < 3; k++) 
            {
                for (int j = 0; j < 3; j++) 
                {
                    Console.Write(num[k, j]+"");
                }
                Console.WriteLine();
            }
        }
    }
}
```