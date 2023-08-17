## Example of a Class 
 
Let’s create a Person class: 
```csharp
class Person
{
  int age;
  string name;
  public void SayHi()
  {
    Console.WriteLine("Hi");
  }
}
```
The code above declares a class named Person, which has age and name fields as well as a SayHi method that displays a greeting to the screen.

You can include an access modifier for fields and methods (also called members) of a class. Access modifiers are keywords used to specify the accessibility of a member.

A member that has been defined public can be accessed from outside the class, as long as it's anywhere within the scope of the class object. That is why our SayHi method is declared public, as we are going to call it from outside of the class.

- You can also designate class members as private or protected. This will be discussed in greater detail later in the course. If no access modifier is defined, the member is private by default.

## Example of a Class Part 2
Now that we have our Person class defined, we can instantiate an object of that type in Main.

The new operator instantiates an object and returns a reference to its location:
```csharp
class Person {
  int age;
  string name;
  public void SayHi() {
    Console.WriteLine("Hi");
  }
}
static void Main(string[] args)
{
  Person p1 = new Person();
  p1.SayHi();
}
```
The code above declares a Person object named p1 and then calls its public SayHi() method.
- Notice the dot operator (.) that is used to access and call the method of the object.

own personal example:
Fill in the blanks to create an object of type Car and call its horn() method.
```csharp
Car c = new Car();
c.horn();
```

## Example of a Class Part 3
You can access all public members of a class using the dot operator. 

Besides calling a method, you can use the dot operator to make an assignment when valid. 

For example:
```csharp
class Dog
{
  public string name;
  public int age;
}

static void Main(string[] args)
{
  Dog bob = new Dog();
  bob.name = "Bobby";
  bob.age = 3;
  
  Console.WriteLine(bob.age);
}
```

Challenge:

Define a class Welcome which has one public method called WelcomeMessage, and should print "Welcome to OOP" when called.
- Don't forget to add the access specifier - the public keyword.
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
            //create a Welcome object with the same name
            Welcome welcome = new Welcome();
            
            welcome.WelcomeMessage();
        }
    }
    
    class Welcome
    {
        //complete the class, add WelcomeMessage() method
        public void WelcomeMessage() 
        {
            Console.Write("Welcome to OOP");
        }

        
    }
}
```