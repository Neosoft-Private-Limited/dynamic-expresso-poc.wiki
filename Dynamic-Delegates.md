### What are **delegates** ???
* A delegate is a type that represents references to methods with a particular parameter list and return type. When you instantiate a delegate, you can associate its instance with any method with a compatible signature and return type. You can invoke (or call) the method through the delegate instance.

* Delegates are used to pass methods as arguments to other methods. Event handlers are nothing more than methods that are invoked through delegates. You create a custom method, and a class such as a windows control can call your method when a certain event occurs. The following example shows a delegate declaration:       
        `public delegate int Calculate(int x, int y);`

**Using dynamic expresso we can dynamically create a delegate**. 
You can use the `Interpreter.ParseAsDelegate<TDelegate>` method to directly parse an expression into a delegate type that can be easily invoked.

*The following example generates a `Func<Customer, bool>` delegate that can be used in a LINQ where expression.*
```C#
public static void Example1()
{
    var persons = new List<Person> 
    {
        new Person() { Name = "David", Age = 31, Gender = 'M', Country = "US" },
        new Person() { Name = "Mary", Age = 29, Gender = 'F', Country = "UK" },
        new Person() { Name = "Jack", Age = 12, Gender = 'M', Country = "Germany" },
        new Person() { Name = "Marta", Age = 1, Gender = 'F', Country = "Japan" },
        new Person() { Name = "Moses", Age = 23, Gender = 'M', Country = "US" },
    };

    string whereExpression = "person.Age > 18 && person.Gender == 'F'";

    var interpreter = new Interpreter();
    Func<Person, bool> dynamicWhere = interpreter.ParseAsDelegate<Func<Person, bool>>(whereExpression, "person");

    var result = persons.Where(dynamicWhere);

    foreach (var person in result)
    {
        Console.WriteLine($"Name: {person.Name}\nGender: {person.Gender}\nAge: {person.Age}\nCountry: {person.Country}");
    }
}

public class Person
{
    public string Name { get; set; }
    public char Gender { get; set; }
    public int Age { get; set; }
    public string Country { get; set; }
}
```
*Output:-*
```
Name: Mary
Gender: F
Age: 29
Country: UK
```