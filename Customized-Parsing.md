### ℹ️ Introduction
The **Dynamic Expresso** library allows you to customize the expression parser. You can use different options to customize the parser, such as `EnableReflection`, `EnableAssignment`, etc.

*Considering following example with default settings*
```C#
public static void Example1()
{
    try
    {
        Interpreter interpreter = new Interpreter();

        string expression = "typeof(double).GetMethods()";
        var result = interpreter.Eval(expression);
        Console.WriteLine($"{expression} = {result}");

        expression = "typeof(double).Assembly";
        result = interpreter.Eval(expression);
        Console.WriteLine($"{expression} = {result}");
    }
    catch (ParseException e)
    {
        Console.WriteLine(e.Message);
    }
}
```

*Output:-*
```
Reflection expression not allowed. To enable reflection use Interpreter.EnableReflection(). (at index 0).
```

Some reflection methods are blocked to prevent malicious users to call unexpected types or assemblies within an expression.

You can allow the parser to handle the reflection methods by calling the `interpreter.EnableReflection();` method before evaluation.

By default, assignment operators are enabled, to ensure that the user cannot change some values that you don't expect, you can disable assignment operators by using the `interpreter.EnableAssignment(AssignmentOperators.None);`.

*Example*
```C#
public static void Example2()
{
    try
    {
        Interpreter interpreter = new Interpreter();
        //For Enabling Reflection
        interpreter.EnableReflection();

        string expressionForReflection = "typeof(double).GetMethods()";
        var result = interpreter.Eval(expressionForReflection);
        Console.WriteLine($"{expressionForReflection} = {result}");

        expressionForReflection = "typeof(double).Assembly";
        result = interpreter.Eval(expressionForReflection);
        Console.WriteLine($"{expressionForReflection} = {result}");

        //For disabling Assignment
        interpreter.EnableAssignment(AssignmentOperators.None);
        int x = 10;
        interpreter.SetVariable("x", x);

        string expressionForAssignment = "x = 13;";
        var result = interpreter.Eval(expressionForAssignment);
        Console.WriteLine($"After evaluation, x = {x}");

    }
    catch (ParseException e)
    {
        Console.WriteLine(e.Message);
    }
}
```

*Output:-*
```C#
//For interpreter.EnableReflection()
typeof(double).GetMethods() = System.Reflection.MethodInfo[]
typeof(double).Assembly = System.Private.CoreLib, Version=5.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e

//For interpreter.EnableAssignment(AssignmentOperators.None)
Assignment operator '=' not allowed (at index 2).
```