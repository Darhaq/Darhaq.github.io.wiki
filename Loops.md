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