### Introduction
- Operators are the special symbols like +, _, X, /, etc. that perform some action on operands. By using this you can perform various mathematical operation, bitwise or conditional manipulations.
- The ``` Dynamic Expresso ``` library manages a large set of C# operators, and it also respects the C# precedence rules of operators i.e BEDMAS rule of operators.

 **Below is a list of the some of operator types supported in Dynamic Expresso:**

 ``` table of expression ```

Example:
```bash
List<string> expressions = new List<string>()
    {
        "a + b",
        "a - b",
        "a * b",
        "a % b",
    };

    Interpreter interpreter = new Interpreter();
    interpreter.SetVariable("a", 10);
    interpreter.SetVariable("b", 5);            

    foreach (var expression in expressions)
    {
        var result = interpreter.Eval(expression);
        Console.WriteLine("{0} = {1}", expression, result);
    }
```
