### ❓  What is Expression ???
* An expression is a combination of operands (variables, literals, method calls) and operators that can be evaluated to a single value. To be precise, an expression must have at least one operand but may not have any operator.

### ❓ What is Lambda Expression ???
* Lambda expressions in C# are used like anonymous functions, with the difference that in Lambda expressions you don’t need to specify the type of the value that you input thus making it more flexible to use. 
The ‘=>’ is the lambda operator which is used in all lambda expressions. The Lambda expression is divided into two parts, the left side is the input and the right is the expression.

You can use the `Interpreter.ParseAsExpression<TDelegate>` method to directly parse an expression into a C# lambda expression (`Expression<TDelegate>`).

*The following example generates a `Expression<Func<Customer, bool>>` expression that can be used in a `Queryable` LINQ where expression or in any other place where an expression is required like Entity Framework or other similar libraries.*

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
    Expression<Func<Person, bool>> expression = interpreter.ParseAsExpression<Func<Person, bool>>(whereExpression, "person");

    var result = persons.AsQueryable().Where(expression);

    foreach (var person in result)
    {
        Console.WriteLine("Name: {0}\nGender: {1}\nAge: {2}\nCountry: {3}", person.Name, person.Gender, person.Age, person.Country);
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
