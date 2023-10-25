# Arrays & Loops 

It's occasionally necessary to iterate through the elements of an array, making element assignments based on certain calculations. This can be easily done using loops.

For example, you can declare an array of 10 integers and assign each element an even value with the following loop: 
```csharp
int[ ] a = new int[10];
for (int k = 0; k < 10; k++) {
  a[k] = k*2;
}
```
We can also use a loop to read the values of an array.

For example, we can display the contents of the array we just created:
```csharp
for (int k = 0; k < 10; k++) {
  Console.WriteLine(a[k]);
}
```
This will display the values of the elements of the array.


- The variable k is used to access each array element.
- The last index in the array is 9, so the for loop condition is k<10.