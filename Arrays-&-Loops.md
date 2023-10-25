# Arrays & Loops 
## For Loop
It's occasionally necessary to iterate through the elements of an array, making element assignments based on certain calculations. This can be easily done using loops.

For example, you can declare an array of 10 integers and assign each element an even value with the following loop: 
```csharp
int[ ] a = new int[10];
for (int k = 0; k < 10; k++) 
{
  a[k] = k*2;
}
```
We can also use a loop to read the values of an array.

For example, we can display the contents of the array we just created:
```csharp
for (int k = 0; k < 10; k++) 
{
  Console.WriteLine(a[k]);
}
```
This will display the values of the elements of the array.

- The variable k is used to access each array element.
- The last index in the array is 9, so the for loop condition is k<10.

## The foreach Loop 
 
The foreach loop provides a shorter and easier way of accessing array elements.

The previous example of accessing the elements could be written using a foreach loop: 
```csharp
foreach (int k in a) 
{
  Console.WriteLine(k);
}
```
The full code:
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
            int[ ] a = new int[10];
            for (int k = 0; k < 10; k++) {
                a[k] = k*2;
            }
            foreach (int k in a) {
                Console.WriteLine(k);
            }
        }
    }
}
```
The foreach loop iterates through the array a and assigns the value of the current element to the variable k at each iteration of the loop. So, at the first iteration, k=a[0], at the second, k=a[1], etc.


- The data type of the variable in the foreach loop should match the type of the array elements.
Often the keyword var is used as the type of the variable, as in: foreach (var k in a). The compiler determines the appropriate type for var.

## Arrays 
The following code uses a foreach loop to calculate the sum of all the elements of an array: 

```csharp
int[ ] arr = {11, 35, 62, 555, 989};
int sum = 0; 

foreach (int x in arr) {
  sum += x;
}

Console.WriteLine(sum);
```
To review, we declared an array and a variable sum that will hold the sum of the elements.

Next, we utilized a foreach loop to iterate through each element of the array, adding the corresponding element's value to the sum variable.

- The Array class provides some useful methods that will be discussed in the coming lessons.

## Practice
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
            int[] numbers = new int[5];
            int count = 0;
            while (count <5)
            {
                numbers[count] = Convert.ToInt32(Console.ReadLine());
                count++;
            }
            //your code goes here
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
            int[] numbers = new int[5];
            int count = 0;
            while (count <5)
            {
                numbers[count] = Convert.ToInt32(Console.ReadLine());
                count++;
            }
            //your code goes here
            
            // Initialize a variable to store the sum of even numbers
            int evenSum = 0;
            
            // Loop through the array and calculate the sum of even numbers
            for (int i = 0; i < numbers.Length; i++)
            {
                if (numbers[i] % 2 == 0) // Check if the number is even
                {
                    evenSum += numbers[i]; // Add the even number to the sum
                }
            }
            
            // Output the sum of even numbers
            Console.WriteLine(evenSum);
        }
    }
}
```