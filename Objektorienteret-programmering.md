Goals:

1. Eleven kan anvende et objektorienteret programmeringssprog til at udarbejde konsolprogrammer, der indeholder flere klasser og er i overensstemmelse med OOP konceptet.


2. Eleven har en grundlæggende viden om det valgte programmeringssprog/framework.


3. Eleven kan definere og designe egne klasser.


4. Eleven kan erklære og instantiere objekter.


5. Eleven kan redegøre for typer af collections og kan udpege hensigtmæssigt i forhold til et behov.

 

6. Eleven kan anvende en given kodestandard for det pågældende sprog.

 

7. Eleven kan håndtere "exception handling".


8. Eleven kan redegøre for OOP konceptet såsom indkapsling, polymorfi og arv.


9. Eleven kan udarbejde en applikation som gør brug af OOP konceptet.


10. Eleven kan implementere abstrakte klasser og metoder.


11. Eleven kan skelne mellem override og overload af metoder.

 
12. Eleven kan skelne mellem valget af "access modifiers"/virkefelter.

### Example code
the non default constructor has input variables called name and age.
The first class, Child, contains two private fields (name and age), two public constructors and one public method. The second class, StringTest, is used to contain Main.

```cs

class Child

{
    private int age;
    private string name;

    // Default constructor:
    public Child()
    {
        name = "N/A";
    }

    // Constructor:
    public Child(string name, int age)
    {
        this.name = name;
        this.age = age;
    }

    // Printing method:
    public void PrintChild()
    {
        Console.WriteLine("{0}, {1} years old.", name, age);
    }
}

class StringTest

{
    static void Main()
    {
        // Create objects by using the new operator:
        Child child1 = new Child("Craig", 11);
        Child child2 = new Child("Sally", 10);

        // Create an object using the default constructor:
        Child child3 = new Child();

        // Display results:
        Console.Write("Child #1: ");
        child1.PrintChild();
        Console.Write("Child #2: ");
        child2.PrintChild();
        Console.Write("Child #3: ");
        child3.PrintChild();
    }
}
/* Output:
    Child #1: Craig, 11 years old.
    Child #2: Sally, 10 years old.
    Child #3: N/A, 0 years old.
*/
```

### Method

A method is always within  an object, therefore making functions in C# is hardly seen though it is possible.
A method can be defined within a class, which is a type.

Properties are the ones defined by get, set.
They are actually functions in disguise.
You can define  custom get and set methods for each property.

Fields are data stored directly on the class/object. They are actually variables.

Methods are a subtype of a function, specific to OOP.
It is simply a function owned by a class.