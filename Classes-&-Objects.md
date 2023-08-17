## Part 1
- An object is called an instance of a class

- Just as a built-in data type is used to declare multiple variables, a class can be used to declare multiple objects. As an analogy, in preparation for a new building, the architect designs a blueprint, which is used as a basis for actually building the structure. That same blueprint can be used to create multiple buildings.

- Programming works in the same fashion. We define (design) a class that is the blueprint for creating objects.

- In programming, the term type is used to refer to a class name: We're creating an object of a particular type.

- Once we've written the class, we can create objects based on that class. Creating an object is called instantiation.

## Part 2
- Each object has its own characteristics. Just as a person is distinguished by name, age, and gender, an object has its own set of values that differentiate it from another object of the same type.

- The characteristics of an object are called properties. 

- Values of these properties describe the current state of an object. For example, a Person (an object of the class Person) can be 30 years old, male, and named Antonio.

- Objects aren't always representative of just physical characteristics. 

- For example, a programming object can represent a date, a time, and a bank account. A bank account is not tangible; you can't see it or touch it, but it's still a well-defined object because it has its own properties.

Difference between field and properties:
- a field is a variable (that can be of any type) that is defined inside a class. It can be used to define the characteristics of an object or a class.

- On the other hand, a property is a member of the class that provides an abstraction to set (write) and get (read) the value of a private field.

Fields are variables defined in a class. Mostly, they are declared as a private variable, otherwise, the purpose of encapsulation and abstraction would be compromised

### SYNTAX
```csharp
public class Person
{
    private int age;
    private string name; // declaration of fields
}
```
Properties are also called accessor methods and are declared publicly inside the class. They cannot be implemented alone. They require the declaration of fields before so that they can then read or write them accordingly.

The following shows the program with properties being used:
```csharp
using System;
public class Person{
  private int age; // Field "age" declared
  
  private string name; // Field "name" declared
  
  public int Age{ // Property for age used inside the class
  
    get{        // getter to get the person's age
      return age; 
    }
  
    set{        // setter to set the person's age
      age = value;
    }
  
  }
  
  public string Name{ // Property for name used inside the class
  
    get{              // getter to get the person's name
      return name;
    }
  
    set{            // setter to set the person's name
      name = value;
    }
  
  }
}

public class Program{
  
  public static void Main()
  {
  
    Person p1 = new Person();
  
    p1.Age = 25; // setting the age. Note that Property "Age"
                  // is used and not the field "age" as it is private 
  
    Console.WriteLine("Person Age is : {0}", p1.Age); // printing person's age

    p1.Name = "Bob";

    Console.WriteLine("Person Name is: {0}", p1.Name); // printing person's name

  }
}
```
Explanation

Line 2: We declare a class named Person.

Lines 3–5: We declare two fields named age and name. We mostly declare the fields privately.

Lines 7–30: We define the properties Age and Name that contain the setters and getters to read and write the age (field) and name (field), respectively.

Line 37: We declare an instance p1 of the defined class.

Lines 39 and 44: The property Age and Name sets the value for the field age and name respectively.

Lines 42 and 46: The property Age and Name gets and prints the value of the field age and name respectively.