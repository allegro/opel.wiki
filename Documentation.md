## Contents
- [The Basics](#the-basics)
    - [Maths in opel](#maths-in-opel)
    - [Strings](#strings)
    - [Value comparison](#value-comparison)
    - [Logical operators](#logical-operators)
    - [Value declaration](#value-declaration)
    - [Conditions](#condition)
- [Custom functions and values](#custom-functions-and-values)
	- [Building custom function](#building-custom-function)
	- [Register values and functions in engine](#register-values-and-functions-in-engine)
	- [Using eval context](#using-eval-context)
- [Working with objects](#working-with-objects)
    - [Method calls](#method-calls)
    - [Lists](#lists)
    - [Maps](#maps)
    - [Functions](#functions)
- [Implicit type conversion](#implicit-type-conversion)
	- [Introduction](#introduction)
	- [Built in conversions](#built-in-conversions)
	- [Adding method to classes](#adding-method-to-classes)
	- [Dark side of implicitly](#dark-side-of-implicitly)
	
## The Basics

### Maths in opel

`opel` support basic operation like addition, subtraction, multiplication and division. Native type of number is
[BigDecimal](https://docs.oracle.com/javase/8/docs/api/java/math/BigDecimal.html) so all java numeric primitives
are converted to `BigDecimal`. Below are some examples of mathematical operations as `opel` expression :

```
2 + 2
3 - 7
6 * (3 + 2)
5 / 2 + 1
3.676 + 4.2
```

If expression contains division by zero then evaluation of it failed:

```
String expression = "15 / 0";

engine.eval(expression)
	.whenComplete((result, error) -> System.out.println(error)); //expression will be completed exceptionaly
```

Null in match expressions is treated as zero, ex:

```
null + 3 // result is 3
5 * null // result is 0
```

### Strings

A String literal is a sequence of characters: letters, numbers or symbols and are enclosed within single or double quotation marks. 
For example

```
"Hello, World!"
```

Plus sign (`+`) can be used to add numbers as well as connect strings:

```
'Hello, ' + 'World'
```

Null in string concatenation expressions is treated as empty string:

```
"Hello" + null // result is Hello string
```

Opel allows you to escape strings using `\` character.

```
'Hello, \'World\'!' // Hello, 'World'!
```

Opel does not support any special characters starting with `\`,
so e.g. `\t`, `\n` will be converted to `t` and `n` in runtime. 

```
'He\llo \n, World!' // Hello n, World!
```


### Value comparison

To check the equality of two objects uss the double equals sign

```
'abc' == 'cba' //return false
```

To calculate equality `opel` use [equals](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html#equals-java.lang.Object-) method.

If you would like to check relation between to objects there are for operators

- grater then `>`
- grater or equals `>=`
- lower then `<`
- lower or equals `<=`

For example

```
'abc' > 'cba' //return false
5 >= 5 //return true
x < y //return true
12 <= 2 //return false
```

To calculate relation `opel` use [Comparable](https://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html) interface.

### Logical operators

There are two logical operators: `and` and `or`

```
true and false
```

```
2>4 or 3==4
```

### Value declaration

To declare a value you use `val` key world. Each value declaration mast ends with semicolon

```
val a = 3+4;
val b = a-2;
a*b
```

Value is immutable and you can not assign other value to declared value.

### Condition

If we need to make a simple decision you can use `if else` expression (not statements). In opel `if` expression return value

```
if (3 > 2) 'passed' else 'failed' //return "passed" string
```

If expression may by assigned to `val` or use everywhere where you can use a regular values.

```
val x = if (3 > 2) 'passed' else 'failed';
x + '!' //return "passed!" string
```

## Custom functions and values

Simple expressions like `2+2*2` are executed in the same thread in which `eval` was called.
To feel the real power of `opel` asynchrony you have to add a source of time-consuming operations.

### Building custom function

To create custom function `OpelAsyncFunction` interface has to be implemented. It's a well known *adapter design pattern*.

```java
public class ExampleTemperatureFunction implements OpelAsyncFunction<BigDecimal> {
    @Override
    public CompletableFuture<BigDecimal> apply(List<CompletableFuture<?>> args) {
        return args.get(0).thenApply(city -> {
            // add code to call external service about temperature in given city
            return BigDecimal.valueOf(22);
        });
    }
}
```

### Register values and functions in engine

When you build `OpelEngine` by `OpelEngineBuilder` you can simply add value to it. You can add the 
completed values as well as `CompletableFuture`:

```java
OpelEngine engine = OpelEngineBuilder.create()
	.withValue("a", CompletableFuture.completedValue(2))
	.withCompletedValue("b", 5)
	.build();

String expression = "a*a + b";

engine.eval(expression)
	.whenComplete((result, error) -> System.out.println(result));
```

In the same way as values you can register functions. If registered value is of type `OpelAsyncFunction` you can
use it as a function (how to implement your own functions is explained in 
[Building custom function](#building-custom-function) section):

```java
OpelEngine engine = OpelEngineBuilder.create()
	.withFunction("myFunctionName", new ExampleTemperatureFunction())
	.build()
```

Then myFunctionName is available in engine and can be call:

```java
String expression = "myFunctionName('arg1', 'arg2') * 100";
engine.eval(expression)
	.whenComplete((result, error) -> System.out.println(result));
```

### Using eval context

In many situations functions results or values depend on some context. For example in a wab application custom function 
returns information about signed in user depending on HTTP request. In `opel` the solution for that issue is 
`EvalContext` interface. You can provide your functions and values implementing your own `EvalContext` or you can 
build it using `EvalContextBuilder` - it is similar to register function and values in engine:

```java
OpelEngine engine = OpelEngineBuilder.create().build();

EvalContext context = EvalContextBuilder.create()
	.withCompletedValue('userName', 'Signed in user name')
	.withFunction('userInfo', new UserInfoFunction()) // do not forget to create custom function UserInfoFunction
	.build();

String expression = "'Hello ' + userName";

engine.eval(expression, context)
	.whenComplete((result, error) -> System.out.println(result));
```

If function or value is provided by both `EvalContext` and is registered in `Engine`, value from context override engine 
value - context has higher priority:

```java
OpelEngine engine = OpelEngineBuilder.create()
	.withCompletedValue('userName', 'anonymous')
	.build();

EvalContext context = EvalContextBuilder.create()
	.withCompletedValue('userName', 'Elvis Presley') //this value override value from engine
	.build();

String expression = "'Hello ' + userName";

engine.eval(expression, context)
	.whenComplete((result, error) -> System.out.println(result)); // print 'Hello Elvis Presley'
```

## Working with objects

### Method calls

On each object you can call its methods using dot notation e.g.

```
'Hello, World!'.length()
```

It is powerful feature but it may cause a security hole when someone obtain confidential information about our system
writing expression beginning like

```
'anyObject'.getClass().getClassLoader()
```

To prevent such a situation you can implement `MethodExecutionFilter` interface and register it in engine.
`opel` support two implementation of this interface `ALLOW_ALL` and `DENY_ALL`. The first one is set by default.
To set the `MethodExecutionFilter` just call `withMethodExecutionFilter` method when building the engine

```
OpelEngine engine = OpelEngineBuilder.create()
	.withMethodExecutionFilter(MethodExecutionFilters.DENY_ALL)
	.build();
```

### Lists

To instantiate a list use json like notation

```
val aList = ['a', 'b', 'c'];
```

You can access list element by it index

```
val aList = ['a', 'b', 'c'];
aList[1] // return b string
```

or using list method [Method calls](#method-calls)

```
val aList = ['a', 'b', 'c'];
aList.get(1) // return b string
```

### Maps

Similar to list you can instantiate maps with json notation

```
val aMap = {'a': 1, 'b': 2, 'c': 3};
```

You can access map element by it key with dot notation

```
val aMap = {'a': 1, 'b': 2, 'c': 3};
aList.a // return 1
```

or by brackets notation

```
val aMap = {'a': 1, 'b': 2, 'c': 3};
aList['a'] // return 1
```

or using list method [Method calls](#method-calls)

```
val aMap = {'a': 1, 'b': 2, 'c': 3};
aList.get('a') // return 1
```

### Functions

In opel you can instantiate function using syntax:

- arguments names in round brackets
- arrow `->`
- function body

For example

```
() -> 'Hello, World!'
```

```
(x) -> -x
```

```
(x, y) -> x*x + y*y
```

There is no limit for number of arguments.

For one argument function round brackets are optional so you can write

```
x -> -x
```

If you would like to declare the value in the function body you can enclose function body in braces (`{}`)

```
(x, y) -> {
    val a = x*x;
    val b = y*y;
    a+b
}
```

Instantiated function may be used like other expressions. You can for example assign it to value

```
val fun = x -> x*x;
```

To call function put arguments between parentheses

```
(x, y) -> {x*x + y*y}(1, 2) //return 5
```

```
val fun = x -> x*x;
fun(2) //return 4
```

`opel` expression may return function. In this case it is returned to client as `OpelAsyncFunction` interface

```java
String expression = "(x, y) -> x*x + y*y";

engine.eval(expression)
	.whenComplete((result, error) -> System.out.println(result.apply(Arrays.asList(2, 3)))); // print 13
```

## Implicit type conversion

### Introduction

`opel` base on [java](https://www.java.com) and is statically typed language. This fact can complicate writing simple 
expression like:

```
2 + '2'
```

or a little more complicated

```
'number of items: ' + items.size()
```

where items is a custom value with method `size()` returning numeric type. With the default engine configuration these 
expression fails.

To fix it you can register custom function and call it explicitly in expression:

```
'number of items: ' + intToStr(items.size())
```

but it introduces too much noise.

To solve this problem `opel` is equipped with a mechanism of implicit type conversion. You can add your conversion 
using `OpelEngineBuilder`. For example to create conversion from `BigDecimal` to `String` just write:

```java
OpelEngine engine = OpelEngineBuilder.create()
	.withImplicitConversion(BigDecimal.class, String.class, num -> num.toPlainString())
	.build();
```

Then you can add numbers and strings:

```java
String expression = "2 + '2'";
engine.eval(expression)
	.whenComplete((result, error) -> System.out.println(result)); // print "22"
```

Implicit conversions in `opel` are not syllogism, if conversion from `A` to `B` exist and from `B` to `C`, this 
does not mean that conversion from `A` to `C` exist.

### Built in conversions

`opel` primary number type is [BigDecimal](https://docs.oracle.com/javase/8/docs/api/java/math/BigDecimal.html) and 
any number literals are converted to `BigDecimal`. To achieve it `opel` registered converters to and from `BigDecimal` 
for types: `Long`, `Integer`, `Short`, `Byte`, `Double`, `Float`. That converters have global scope and they are used 
wherever BigDecimal conversion is required (e.g. when method argument is `int` type but `BigDecimal` was given).

### Adding method to classes

With implicit conversion it is easy to add new method to existing object. For example if we would like to add to old 
`String` a method `palindrome` with check if string is a palindrome or not, we can create new class with this method
and register implicit conversion from `String` to own class (You can find more about calling method in 
[Method calls](#method-calls) section), e.g.

```java
public class MyString {
    private final String origin;
    
    public MyString(String origin) {
        this.origin = origin;
    }

    public boolean palindrome() {
        //TODO
    }
}
```

```java
OpelEngine engine = OpelEngineBuilder.create()
	.withImplicitConversion(String.class, MyString.class, str -> new MyString(str))
	.build();

String expression = "'put it up'.palindrome()";

engine.eval(expression)
	.whenComplete((result, error) -> System.out.println(result));
```

### Dark side of implicitly

Implicit conversion can smooth expression but when there are many of conversion result can surprise you. For example 
if both conversion from `String` to `BigDecimal` and from `BigDecimal` to `String` are registered and you evaluate 
expression `2 + '2'` you have to know rules in order to know whether a result is '22' or 4. Totally twisted case is 
when you add instances of `Foo` class (or other not regular class) and you have converters from `Foo` both to `String` 
and `BigDecimal`.

The generic rules of conversions for operators are:
- *rule 1st.* if left type does not require conversion, it is checked whether there is a conversion for right type
- *rule 2nd.* if right type does not require conversion, it is checked whether there is a conversion for left type
- *rule 3rd.* checked whether there is a conversion for left and right type

The `+` operator is specific because it is defined not only for numbers but also for strings. In conflict situation 
conversion to number has higher priority - *rule 4th* - sum above concatenation.

As if that were not enough, everything is further complicated by null values. In arithmetic nulls are treated as zero 
(*rule 5th*), in string concatenation nulls are treated as empty strings (*rule 6th*).

When we merge all those rules we can prepare `+` operator calculation flow:

1. if both arguments are null then return `0` (rule 4th and 5th)
2. else if right is null and left is `BigDecimal` or `String` then return left (rule 1st and 5th and 6th)
3. else if right is null and left can be converted to `BigDecimal` then return converted left (rule 3rd and 4th and 5th)
4. else if right is null and left can be converted to `String` then return converted left (rule 3rd and 4th and 6th)
5. else if left is null and right is `BigDecimal` or `String` then return right (rule 2nd and 5th and 6th)
6. else if left is null and right can be converted to `BigDecimal` then return converted right (rule 3rd and 4th and 5th)
7. else if left is null and right can be converted to `String` then return converted right (rule 3rd and 4th and 6th)
8. else if left and right is `BigDecimal` then return sum of left and right (rule 4th)
9. else if left and right is `String` then return concatenation of left and right (rule 4th)
10. else if left is `BigDecimal` and right can be converted to `BigDecimal` then return sum of left and converted right (rule 1st and 4th)
11. else if left is `String` and right can be converted to `String` then return concatenation of left and converted right (rule 1st and 4th)
12. else if right is `BigDecimal` and left can be converted to `BigDecimal` then return sum of converted left and right (rule 2nd and 4th)
13. else if right is `String` and left can be converted to `String` then return concatenation of converted left and right (rule 2nd and 4th)
14. else if left can be converted to `BigDecimal` and right can be converted to `BigDecimal` then return sum of converted left and converted right (rule 3rd and 4th)
15. else if left can be converted to `String` and right can be converted to `String` then return concatenation of converted left and converted right (rule 3rd and 4th)
16. else failed

Let's back to `2 + '2'` example when both conversions from `String` to `BigDecimal` and from `BigDecimal` to `String` 
are registered. The result is `4` because left argument type is a `BigDecimal`. Let's switch arguments and analyze 
expression `'2' + 2`. The result of this one is `'22'` becouse left argument is `String` type.

It shows that abuse of implicit could lead to a situation in which understanding of simple expression `a + b` will 
require a certificate. Use implicit conversion carefully and only if its behavior is intuitive.
