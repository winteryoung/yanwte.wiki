# Quick Start

Yanwte doesn't require you to do any setup on startup. Require Yanwte in the POM, that's it.

## Combinators

### Intention

[JDK ServiceLoader][serviceloader] provides a way of retrieving the implementation array for a specific interface. But, like Eclipse, there's no way to define what is the relationship between the implementations. How they cooperate together to fulfill the interface is unknown. It's up to the user that got the array to decide.

[serviceloader]: https://docs.oracle.com/javase/8/docs/api/java/util/ServiceLoader.html

This is has an inconvenient point. Suppose I released an interface as an SPI. I don't need to open it fully to others. I want to keep some control. This is especially useful for platforms in large corporations where inter-department development is often.

### Solution

Define a tree to describe the relationship between the implementations of a specific SAM (single abstract method) interface. The tree and any of its sub trees satisfies that given an input, it will output a value or null.

Example. In an e-commerce system, we need to constrain how much quantity of a commodity a customer can buy at most, at one time.

```java
public interface BuyQuantityLimit {
    Integer getQuantity(Context context, Merchandise merchandise, User buyer);
}
```

As the maintainer of the platform, you have a default implementation that doesn't constrain the quantity.

```java
class DefaultBuyQuantity implements BuyQuantityLimit {
    public Integer getQuantity(Context context, Merchandise merchandise, User buyer) {
        return Integer.MAX_VALUE;
    }
}
```

Then a colleague from another department needs to query the constraint by a RPC.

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

As the maintainer of the platform, you know your colleague's implementation takes precedence over the default. (in Kotlin code)

```kotlin
class BuyQuantityLimitProvider : ExtensionPointProvider() {
    override fun tree(): Combinator {
        return chain(
                extOfClass(BuyQuantityFromService::class.java),
                extOfClass(DefaultBuyQuantity::class.java)
        )
    }
}

val buyQuantityLimit = YanwteContainer.getExtensionPointByClass(BuyQuantityLimit::class.java)!!
val quantity = buyQuantityLimit.getQuantity(context, merchandise, buyer)
```

This is how you define priority, using the `chain` combinator. This combinator is effectively the same as the chain of responsibility design pattern.

There are other combinators. Please see the [[combinators|Combinators]] chapter.

## ExtensionPointProvider

### Intention

The combinators need a place to be used, and that's `ExtensionPointProvider`. `ExtensionPointProvider` is the thing that connects your SAM interface with your implementations, and it's where the relationships of the implementations are defined.

### Solution

We've already seen it in the above code. It was written in Kotlin. Let's see it in Java.

```java
public class BuyQuantityLimitProvider extends ExtensionPointProvider {
    @Override
    protected Combinator tree() {
        return chain(
                extOfClass(BuyQuantityFromService.class),
                extOfClass(DefaultBuyQuantity.class)
        );
    }
}

BuyQuantityLimit buyQuantityLimit = YanwteContainer.INSTANCE.getExtensionPointByClass(BuyQuantityLimit.class);
int quantity = buyQuantityLimit.getQuantity(context, merchandise, buyer);
```

## Restrictions

Due to the complexity of byte code instructions on primitive types. Yanwte currently doesn't support primitive types as the parameter types or the return type of an extension interface. But void return type is supported.

Extension points and extensions of nested classes are not supported.