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
