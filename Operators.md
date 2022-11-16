### ℹ️ Introduction
- Operators are the special symbols like +, -, X, /, etc. that perform some action on operands. By using this you can perform various mathematical operation, bitwise or conditional manipulations.
- The ``` Dynamic Expresso ``` library manages a large set of C# operators, and it also respects the C# precedence rules of operators i.e BEDMAS rule of operators.
- Operator precedence and associativity determine the order in which the operations in an expression are performed.
You can use parentheses to change the order of evaluation imposed by operator precedence and associativity.
- In  Dynamic Expresso uses  interpreter.Eval method to evaluates an expression to an object.

 **Below is a list of the some of operator types supported in Dynamic Expresso:**

 <html>
<body>
<!--StartFragment-->
<table>
<tr><th>Type</th> <th>Operators</th></tr>
<tr><th>Arithmetic </th><td>-, +, *, /, %</td</tr>
<tr><th>Logical </th><td>&&, \\|\\|, !, ^</td</tr>
<tr><th>Comparison </th><td>==,!=, >, <, >=, <=</td</tr>
<tr><th>String Concatenation</th><td> +</td</tr>
<tr><th>Assignment</th><td> =,</td</tr>
<tr><th>Others</th><td>., new, (), [], ?:, ??, typeof</td</tr>

</table>
<!--EndFragment-->
</body>
</html>


**Example:**

```C#
    string expression = "(2.00 + 2.00) * 2.00";

    Interpreter interpreter = new Interpreter();
    var result = interpreter.Eval(expression);

    Console.WriteLine("{0} = {1}", expression, result);
```


**Example to evaluate list of expressions:**
```C#
   List<string> expressions = new List<string>()
    {
        "param1 + param2",
        "param1 - param2",
        "param1 * param2",
        "param1 % param2",
    };

    Interpreter interpreter = new Interpreter();
    interpreter.SetVariable("param1", 10);
    interpreter.SetVariable("param2", 5);            

    foreach (var expression in expressions)
    {
        var result = interpreter.Eval(expression);
        Console.WriteLine("{0} = {1}", expression, result);
    }
```
Type	Operators
[Arithmetic](https://riptutorial.com/dynamic-expresso/learn/100008/operators#arithmetic)	-, +, *, /, %
[Logical](https://riptutorial.com/dynamic-expresso/learn/100008/operators#logical)	&&, \|\|, !, ^
[Comparison](https://riptutorial.com/dynamic-expresso/learn/100008/operators#comparison)	==,!=, >, <, >=, <=
[Assignment](https://riptutorial.com/dynamic-expresso/learn/100008/operators#assignment)	=,
[String Concatenation](https://riptutorial.com/dynamic-expresso/learn/100008/operators#string-concatenation)	+
[Others](https://riptutorial.com/dynamic-expresso/learn/100008/operators#others)	., new, (), [], ?:, ??, typeof