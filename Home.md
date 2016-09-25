# epel expression language documentation

## Contents
- [A Brief Example](#a-brief-example)
- [Custom functions and values](#custom-functions-and-values)
	- [Building custom function](#building-custom-function)
	- [Register functions in engine](#register-functions-in-engine)
	- [Register values in engine](#register-values-in-engine)
	- [Using eval context](#using-eval-context)
- [Implicit type conversion](#implicit-type-conversion)
	- [Introduction](#introduction)
	- [Built in conversions](#built-in-conversions)

## A Brief Example

When evaluating simple expressions, opel use only `OpelEngine` class and `eval` method. Remember that `opel` always return [CompletableFuture](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/CompletableFuture.html).

```java
String expression = "2 * 3 + 4";
OpelEngine engine = OpelEngineBuilder.create().build()
engine.eval(expression)
	.whenComplete((result, error) -> System.out.println(result));
```

this expression is transformed to equivalent code:

```java
CompletableFuture.completedFuture(2)
    .thenCombine(CompletableFuture.completedFuture(3), (l, r) -> l * r)
    .thenCombine(CompletableFuture.completedFuture(4), (l, r) -> l + r)
    .whenComplete((result, error) -> System.out.println(result));
```

As you see, `opel` efficiently hides boilerplate of the CompletableFuture API.

## Custom functions and values

Simle expressions like `2+2*2` are executed in the same thread in which the method `eval` was called.
To taste the real power of `opel` asynchrony, you have to add a source of time-consuming operations.

### Building custom function

To create custom function, `OpelAsyncFunction<T>` interface has to be implemented. It is an implementation of the well known adapter design pattern.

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

### Register functions in engine

When you build `OpelEngine` by `OpelEngineBuilder` you can simply add functions to it (how to implement own function is present in [Building custom function](#building-custom-function) section):

```java
OpelEngine engine = OpelEngineBuilder.create()
	.withFunction("myFunctionName", new ExampleTemperatureFunction())
	.build()
```

Then myFunctionName is avalable in engine and can be call:

```java
String expression = "myFunctionName('arg1', 'arg2') * 100";
engine.eval(expression)
	.whenComplete((result, error) -> System.out.println(result));
```

### Register values in engine

In the same way as the functions you can register values using `OpelEngineBuilder`. You can add the completed values as well as `CompletableFuture`:

```java
OpelEngine engine = OpelEngineBuilder.create()
	.withVariable("a", CompletableFuture.completedValue(2))
	.withCompletedVariable("b", 5)
	.build();

String expression = "a*a + b";

engine.eval(expression)
	.whenComplete((result, error) -> System.out.println(result));
```

### Using eval context

In many sytuation functions results or values depend on some context. For example in wab application custom function returns information about signed in user depends on HTTP request. In `opel` the solution for that issue is `EvalContext` interface. You can provide your functions and values implementing your own `EvalContext` or you can build it using `EvalContextBuilder` - it is similar to register function and values in engine:

```java
OpelEngine engine = OpelENgineBuilder.build();

EvalContext context = EvalContextBuilder.create()
	.withCompletedVariable('userName', 'Signed in uest name')
    .withFunction('userInfo', new UserInfoFunction()) // do not forget to create custom function UserInfoFunction
    .build();
    
String expression = "'Hello ' + userName";

engine.eval(expression, context)
    .whenComplete((result, error) -> System.out.println(result));
```

If function or value is provided by both `EvalContext` and is registered in `Engine`, value from context override engine value - context has higher priority:

```java
OpelEngine engine = OpelENgineBuilder
	.withCompletedVariable('userName', 'anonymous')
	.build();

EvalContext context = EvalContextBuilder.create()
	.withCompletedVariable('userName', 'Elvis Presley') //this value override value from engine
    .build();
    
String expression = "'Hello ' + userName";

engine.eval(expression, context)
    .whenComplete((result, error) -> System.out.println(result)); // print 'Hello Elvis Presley'
```

## Implicit type conversion

### Introduction

`opel` base on [java](https://www.java.com) and is statically typed language. This fact can complicate writing simple expression like:

```
2 + '2'
```

or a little more complicated

```
'number of items: ' + items.size()
```

where items is custom value with method `size()` returns numeric type. With the default engine configuration these expression failed.

To fix it you can register custom function and call it explicitly in expression:

```
'number of items: ' + intToStr(items.size())
```

but it introduces too much noise.

To solve this problem `opel` is equipped with a mechanism of implicit type conversion. You can add your conversion using `OpelEngineBuilder`. For example to create conversion from `BigDecimal` to `String` just write:

```java
OpelEngine engine = OpelENgineBuilder
	.withImplicitConversion(BigDecimal.class, String.class, num -> num.toPlainString())
	.build();
```

Then you can add numbers and strings:

```java
String expression = "2 + '2'";
engine.eval(expression)
    .whenComplete((result, error) -> System.out.println(result)); // print "22"
```

### Built in conversions

`olep` primary number type is [BigDecimal](https://docs.oracle.com/javase/8/docs/api/java/math/BigDecimal.html) and any number literals are converted to `BigDecimal`. To achieve it `opel` registered converters to and from `BigDecimal` for types: `Long`, `Integer`, `Short`, `Byte`, `Double`, `Float`. That converters have global scope and they are used wherever BigDecimal conversion is required (e.g. when method argument is `int` type but `BigDecimal` was given).