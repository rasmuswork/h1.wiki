Below is the comprehension goals of the course for fundamental programing.

1.Eleven kan anvende et programmeringssprog til at udarbejde mindre konsol
programmer, herunder fejlfinde og teste dem.

2. Eleven kan vælge en hensigtsmæssig datatype til en opgave.

3. Eleven kan oprette og gøre brug af både enkelt og
multidimensionelle arrays.

4. Eleven kan erklære og anvende simple metoder.

5. Eleven kan diagrammere sit arbejde.

6. Eleven kan benytte forskellige kontrolstrukturer.

7. Eleven kan erklære og bruge variable samt konstanter.

8. Eleven kan redegøre for brugen af kodekommentar.

9. Eleven kan versionsstyre sit arbejde.

10. Eleven kan benytte et debugging værktøj.

11. Eleven kan vælge hensigtsmæssige datatyper til variable og metoder.

12. Eleven kan erklære og oprette metoder i et objekt med og uden returværdi og
parametre, samt gøre brug af disse.

***
## Wiki part

# How is a class defined?

![Capture-min](https://github.com/rasmuswork/h1/assets/58067326/eececb74-8e8d-4ff2-8f6b-54559f10c92e)

Let's start with the buildup of a class

Public class Person{
}
The first part "public" is the access modifier.

2nd part "class" is the keyword, "person" is the name of the class being defined. 
This creates a template that can be used to instantiate a new object.
It has no methods or properties yet.

To add fields to the class we can write as following: 

public class Person

{

    public string FirstName { get; set; }

    public string LastName { get; set; }

    public string Address { get; set; }

    public int PhoneNumber { get; set; } = 0;

    public int age { get; set; } = 0;
}

***

Now we have defined the type, that is person.
other classes can now inherit these fields.
Some of them have a default value set already, that is 0.

### Access modifiers
[public](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/public): The type or member can be accessed by any other code in the same assembly or another assembly that references it. The accessibility level of public members of a type is controlled by the accessibility level of the type itself.

[private](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/private): The type or member can be accessed only by code in the same class or struct.

[protected](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/protected): The type or member can be accessed only by code in the same class, or in a class that is derived from that class.

[internal](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/internal): The type or member can be accessed by any code in the same assembly, but not from another assembly. In other words, internal types or members can be accessed from code that is part of the same compilation.

[protected internal](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/protected-internal): The type or member can be accessed by any code in the assembly in which it's declared, or from within a derived class in another assembly.

[private protected](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/private-protected): The type or member can be accessed by types derived from the class that are declared within its containing assembly.

### What is a constructor?

A constructor is a special method that can be used to initialize objects, a class needs to be initialized before it makes an object. A class is a type.
a class in itself is a reference type and is null until you initialize by using the 'new' operator.
A constructor can be used without any parameters (input) and will instead use the defaults of the class.
the parameter less version is provided by the C# compiler, It initializes fields to their default values.

    // Constructor
    public Person(string personName, int personAge)
    {
        name = personName;
        age = personAge;
    }
the string `personName` and int `personAge` is the input **parameters** you can call them ANYTHING it does not have to be named closely to what you are trying to input it into. Often the parameters are named like the fields they are trying to input into, but they don't need to be. The important thing is to ensure that that you call the parameters the correct data type so you can input it.

You can also see a constructor as a way of defining just what can be passed into the class to fill out the fields of it.

The default constructor is called by calling the a constructor without any parameters. as in:

public Person()
{
name = "N/A";
}

// Usage
`Person person = new Person("John", 25);` // Calling the constructor to create a new Person object

The parameters are filled with a string "john" and an int "25" the new keyword is used to create the object. The type is Person.

### Abstract Class

An abstract class is a class that cannot be directly used to create objects. To access it it must be inherited from another class.

An abstract method can only be used in an abstract class, the body is provided by the derived class.

### Overloading methods

With overloading we can make a method have the same method but have different parameters at the same time. 

int MyMethod(int x)
float MyMethod(float x)
double MyMethod(double x, double y)

As the example we can see it now has multiple parameters while still using the same name.
We can use it to for example, make a method that works for both int and doubles as seen below:
// Example of overloading

    static int PlusMethod(int x, int y)
    {
      return x + y;
    }

    static double PlusMethod(double x, double y)
    {
      return x + y;
    }

    static void Main(string[] args)
    {
      int myNum1 = PlusMethod(8, 5);
      double myNum2 = PlusMethod(4.3, 6.26);
      Console.WriteLine("Int: " + myNum1);
      Console.WriteLine("Double: " + myNum2);
    }  

### Overriding
Overriding is about changing the behavior of a method that _already exists_ in a parent class, in a child class.
It lets the child class provide _its own implementation of a method that was already defined in the parent class_.

The method in the child class must have the same name, return type, and parameters as the method in the parent class.

When you call the method on an object, the actual type of the object determines which implementation to use.