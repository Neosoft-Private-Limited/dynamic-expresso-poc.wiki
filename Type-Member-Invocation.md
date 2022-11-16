### ℹ️ Introduction

- Dynamic Expresso allows you to access any member of such as method, field, property, or constructor of any .NET type. You can also add additional types and use their members in your expression.

### Example:
You need to create a AccessMemberDemo.cs class in which you have defined field, property, method, etc. as below.

```C#
        public int fieldVal;
        public int Val1 { get; set; }

        public int Evaluate(int value)
        {
            return 2 * value + 3;
        }

        public void SetFieldValue(int value)
        {
            fieldVal = value;
        }
```
 
**Now you can see how to access this class members in your expression**

```C#
    Interpreter interpreter = new Interpreter();
    interpreter.Reference(typeof(AccessMemberDemo));
    interpreter.SetVariable("demoObj", new AccessMemberDemo()
    {
         Val1 = 10
     });

    var result = interpreter.Eval("demoObj.Evaluate(demoObj.fieldVal + demoObj.Val1)");
    Console.WriteLine(result);
```

You can reference any other custom .NET type by using ``` Interpreter.Reference ``` method. So here we have register our class reference type in the interpreter.

