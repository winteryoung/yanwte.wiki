# Installation

The current version of Yanwte is `1.2.0-beta-3`.

Maven:

```xml
<dependency>
  <groupId>com.github.winteryoung</groupId>
  <artifactId>yanwte-core</artifactId>
  <version>${yanwte-version}</version>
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

Integrating with Spring lets you inject resources managed by Spring into your extensions like RPC services. First please reference `yanwte-spring` in your pom.

```xml
<dependency>
  <groupId>com.github.winteryoung</groupId>
  <artifactId>yanwte-spring</artifactId>
  <version>${yanwte-version}</version>
</dependency>
```

The define a bean of type `YanwteSpringHook` in your Spring application context, and define your extensions as beans. It's done. But remember to give it the base package name of your program. This is **important**. Because if you give it wrong, it can affect other jars.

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

An extension space is a Java/Kotlin package that contains your extensions. You can group your extension into different spaces (packages) according to the nature of your business. There's no definitive way to say what extensions shall be placed in an extension group, what other extensions shall be placed in another group. It's up to the developer. But through our observations in the years, it's usually not a problem to achieve consensus on how to dividing extension spaces.

Usually you just place extensions in your package. You can also place an explicit extension space class in the package to describe what the special properties are of your extension space are.

```kotlin
class ExtensionSpace : YanwteExtensionSpace() {
    override fun initializeImpl() {
        addFriendExtSpace("integrationTests.mixedTest.extspace2")
    }
}
```

Just know we can define this class in an extension space. The concrete meaning will be described in the next chapter.

# Data Extensions

The previous extensions can be viewed as behavioral extensions. What if we want data extensions? In large scale SOA applications, an application typically provides one kind of services. That usually implies a relatively big business flow is shared between the services, thus a relatively big context is inevitable. If you a back-end RPC/web service developer, you know what I am talking about. That context can be big and complex. But we can split it into parts that each part belongs to an extension space. Thus make each part some kind of private data of the corresponding extension space.

The context that being extended, we call it data extension point; The split part, we call it data extension. To make a class a data extension point, implement `DataExtensionPoint` interface. To illustrate, let's define a data extension point `Order` and a data extension `KindleOrder`.

```kotlin
class Order : DataExtensionPoint

data class KindleOrder(
        val kindleVersion: Int
)
```

You can think of this as `TestData` contains `TestDataExt`.

```kotlin
class KindleUnitPrice : CalculateUnitPrice {
    override fun getUnitPrice(order: Order): Money {
        val kindleOrder = order.getDataExtension<KindleOrder>()!!
        if (kindleOrder.kindleVersion > 3) {
            return Money.ofCent(order.unitPrice * 0.75)
        }
        return order.unitPrice
    }
}
```

This extension calculates a discounted unit price according the kindle version of the current order. But this kindle version property is proprietary to the extension space of `KindleUnitPrice`.

The invocation of `getDataExtension<KindleOrder>()` triggers the execution of the data extension initializer of this extension space. This initializer constructs the `KindleOrder`. To define it, place a class implementing `YanwteDataExtensionInitializer` in the extension space.

```kotlin
class DataExtensionInitializer : YanwteDataExtensionInitializer() {
    override fun initialize(dataExtensionPoint: DataExtensionPoint): Any? {
        return when (dataExtensionPoint) {
            is Order -> {
                KindleOrder(kindleVersion = 4)
            }
            else -> {
                null
            }
        }
    }
}
```

The initializer is called once and the result is cached afterwards. So it won't be called twice.

## Access Control of Data Extensions

Besides getting the data extension of this extension space, you may want to get the data extension of another extension space by calling `DataExtensionPoint.getDataExtension(extensionSpaceName: String)`. This overload gets the data extension of the given extension space. `extensionSpaceName` is the fully qualified package name.

But be warned, only a *friend* can access the data extension of an extension space. That's kind of like the friend mechanism in C++. The operation need to be authorized. To authorize other extension spaces to access your private data extensions, place a class called `ExtensionSpace` in your extension space.

```kotlin
class ExtensionSpace : YanwteExtensionSpace() {
    override fun initializeImpl() {
        addFriendExtSpace("integrationTests.mixedTest.extspace2")
    }
}
```

That's the code we seen in the chapter [Extension Spaces](#extension-spaces). It says, allow the extensions in "integrationTests.mixedTest.extspace2" to access the data extensions of this extension space. By default, if you don't declare such a class in your package, no access control will be imposed.

## Data Extensions in Java

Kotlin supports method implementation code in interfaces while Java doesn't. So if you implement `DataExtensionPoint`, you have to provide the implementation for the interface. To simplify things, Yanwte provides an abstract class, `BaseDataExtensionPoint4J`. So now the `Order` class just inherits from this class.

```java
public class Order extends BaseDataExtensionPoint4J {
}
```

Or, if you already have a base class, you have to use an interface, you can do the following. But be warned, the following approach is tightly bound to the implementation details of Kotlin, and it may change someday.

```java
public class Order implements DataExtensionPoint {
    @Override
    public <T> T getDataExtension() {
        return DataExtensionPoint.DefaultImpls.getDataExtension(this);
    } 
    
    @Override
    public <T> T getDataExtension(String extSpaceName) {
        return DataExtensionPoint.DefaultImpls.getDataExtension(this, extSpaceName);
    }
}
```