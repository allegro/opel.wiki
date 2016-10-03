# Getting started

## Adding Opel to a project

To use `Opel`, just add this dependency to your project:

### gradle

```groovy
compile group: 'pl.allegro.tech', name: 'opel', version: '1.0.1'
```

### maven

```xml
<dependency>
<groupId>pl.allegro.tech</groupId>
<artifactId>opel</artifactId>
<version>1.0.1</version>
</dependency>
```

And you’re ready to go!

## Creating OpelEngine

```java
OpelEngine engine = OpelEngineBuilder.create().build()
```

## Using OpelEngine to parse and evaluate expressions

```java
String expression = "2 * 3 + 4";
engine.eval(expression)
	.whenComplete((result, error) -> System.out.println(result));
```