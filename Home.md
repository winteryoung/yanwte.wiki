# Installation

Maven:

```xml
<dependency>
  <groupId>com.github.winteryoung</groupId>
  <artifactId>yanwte-core</artifactId>
  <version>1.2.0-beta-1</version>
</dependency>
```

# Introduction

## Combinators

In business programs, we typically face the problem of extending existing programs. To extend your program, you have to have a point to extend from. The standard way is to define such a point as an interface, called extension point. Say we have an extension point that needs to calculate the maximum quantity that a person can buy.

```java
public interface BuyQuantityLimit {
    Integer getQuantity(Context context, Merchandise merchandise, User buyer);
}
```

**Note**, only SAM (single abstract method) interfaces are supported as extension points.

You may choose an implementation that returns the default value, let's call it an extension.

```java
class DefaultBuyQuantity implements BuyQuantityLimit {
    public Integer getQuantity(Context context, Merchandise merchandise, User buyer) {
        return Integer.MAX_VALUE;
    }
}
```

Or you may choose an extension that returns the quantity from a service.

```java
class BuyQuantityFromService implements BuyQuantityLimit {
    // some RPC service
    private BuyQuantityLimitService service;
  
    public Integer getQuantity(Context context, Merchandise merchandise, User buyer) {
        if (context....) {
            return service.getQuantity(merchandise.toDTO(), buyer.toDTO())
        }
        return null;
    }
}
```

The traditional way is to choose an extension based on the current runtime context. This process is done by each extension itself. The way it works is exactly the way the chain of reponsibility works.

Kotlin
```kotlin
ExtensionPointBuilder(BuyQuantityLimit::class.java).apply {
    tree = chain(
            extOfClass(BuyQuantityFromService::class.java),
            extOfClass(DefaultBuyQuantity::class.java)
    )
}.buildAndRegister()

val buyQuantityLimit = YanwteContainer.getExtensionPointByClass(BuyQuantityLimit::class.java)!!
val quantity = buyQuantityLimit.getQuantity(context, merchandise, buyer)
```

Java
```java
new ExtensionPointBuilder<BuyQuantityLimit>(BuyQuantityLimit.class) {{
    setTree(chain(
            extOfClass(BuyQuantityFromService.class),
            extOfClass(DefaultBuyQuantity.class)
    ));
}}.buildAndRegister();

BuyQuantityLimit buyQuantityLimit = YanwteContainer.INSTANCE.getExtensionPointByClass(BuyQuantityLimit.class);
int quantity = buyQuantityLimit.getQuantity(context, merchandise, buyer);
```

If `BuyQuantityLimitFromService` returns a non-null value, `buyQuantityLimit` returns that value. If `BuyQuantityLimitFromService` returns null, `buyQuantityLimit` returns the value returned by `DefaultBuyQuantity`. Like chain of reponsibility, it has the effect of short-circuit.

`chain` is just one of the combinators. Other combinators like `mapReduce` enables you to do custom compositions to extensions. If you want some combinator that doesn't appear in Yanwte, [you can define your own](CustomCombinators). Refer to [combintors](Combinators) to see the complete list of embedded combinators. In essence, these combinators can form a single combinator that is arbitrarily complex to suit your needs.

## Extension Point Builder

As illustrated by the above example, `ExtensionPointBuilder` is the tool to link the combinator to the SAM interface you defined. Invoke `buildAndRegister()` at the end to register the extension point (containing the combinator) to the Yanwte container. Yanwte container is the place where extension points (logically represents the SAM interface), extensions are registered, so the Yanwte can know how to find them.

Note the Java example uses a pair of double braces to initialize the extension point builder.

```java
new ExtensionPointBuilder<BuyQuantityLimit>(BuyQuantityLimit.class) {{
    ...
}}.buildAndRegister();
```

This is bought from [jMock](http://www.jmock.org/). This expression allows us to write some initialization code and invoking the members of `ExtensionPointBuilder`.

## Yanwte Container

Yanwte container is the place where extension points and extensions are registered. An extension point must be registered in order to be used. To register, invoking `buildAndRegister()` method of `ExtensionPointBuilder`.

## Restrictions

Due to the complexity of bytecode instructions on primitive types. Yanwte currently doesn't support primitive types as the parameter types or the return type of an extension interface. But void return type is supported.

Extension points and extensions of nested classes are not supported.

# Spring Integration

Integrating with Spring lets you inject resources managed by Spring into your extensions like RPC services. To do this, place `YanwteSpringHook` as a bean in your Spring application context, and define your extensions as beans. It's done. But remember to give it the base package name of your program. This is **important**. Because if you give it wrong, it can affect other jars.

Say I have a Maven project. All my classes are defined under `com.github.winteryoung.kotlintest`. Create `app.xml` under `src/main/resources`.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE beans PUBLIC "-//SPRING//DTD BEAN 2.0//EN"
        "http://www.springframework.org/dtd/spring-beans-2.0.dtd">
<beans>
    <bean class="com.github.winteryoung.yanwte.YanwteSpringHook">
        <property name="basePackage" value="com.github.winteryoung.kotlintest"/>
    </bean>
    <bean class="com.github.winteryoung.kotlintest.DefaultBuyQuantity"/>
</beans>
```

Note no need to define ids for those beans. Next, start the Spring framework, run our business logic.

```kotlin
fun main(args: Array<String>) {
    ClassPathXmlApplicationContext("app.xml").start()

    ExtensionPointBuilder(BuyQuantityLimit::class.java).apply {
        tree = extOfClass(DefaultBuyQuantity::class.java)
    }.buildAndRegister()

    val buyQuantityLimit = YanwteContainer.getExtensionPointByClass(BuyQuantityLimit::class.java)!!
    val quantity = buyQuantityLimit.getQuantity(Context(), Merchandise(), User())

    println(quantity)
}
```

# Business Shelf

With proper package organization, you can view your business logic in two ways.

* The extension point view
* The extension space view (extension package, illustrated at the [next chapter](#extension-spaces))

We call it a business shelf. This way, we view the core process of your app as a relatively stable thing. Changes are usually done by adding more extensions to your app, if you have dug enough holes (extension points).

Book shelves can be nested. A book in a book shelf can be a book shelf itself. Meaning, we can create extension points in our extensions. Thus, application complexity can be split and managed in a feasible way (like trees, I love trees).

[[images/bizShelf.png]]

# Extension Spaces

A extension space is a Java/Kotlin package that contains your extensions. You can group your extension into different spaces (packages) according to the nature of your business.

# Data Extensions