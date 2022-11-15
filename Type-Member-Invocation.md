### Introduction

- Dynamic Expresso allows you to access any member such as method, field, property, or constructor of any .NET type. You can also add additional types and use their members in your expression.

### Example:
You need to create a class in which you have defined field, property, method, etc. as below.

```bash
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