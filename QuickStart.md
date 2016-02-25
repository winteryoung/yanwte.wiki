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

The traditional way is to choose an extension based on the current runtime context. This process is done by each extension itself. The way it works is exactly the way the chain of responsibility works.

Kotlin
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

Java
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

If `BuyQuantityLimitFromService` returns a non-null value, `buyQuantityLimit` returns that value. If `BuyQuantityLimitFromService` returns null, `buyQuantityLimit` returns the value returned by `DefaultBuyQuantity`. Like chain of reponsibility, it has the effect of short-circuit.

`chain` is just one of the combinators. Other combinators like `mapReduce` enables you to do custom compositions to extensions. If you want some combinator that doesn't appear in Yanwte, [[you can define your own|CustomCombinators]]. Refer to [[combinators|Combinators]] to see the complete list of embedded combinators. In essence, these combinators can form a single combinator that is arbitrarily complex to suit your needs.

## Extension Point Providers

As illustrated by the above example, `ExtensionPointProvider` is the tool to link the combinator to the SAM interface you defined. A provider must have the name like *ExtensionPointName + Provider*. For example, the above example, the extension point interface is `BuyQuantityLimit`, then the provider name must be `BuyQuantityLimitProvider`, and be in the same package. That way, Yanwte can find the provider. Then we can retrieve the extension point instance through `YanwteContainer.getExtensionPointByClass`.

## Restrictions

Due to the complexity of byte code instructions on primitive types. Yanwte currently doesn't support primitive types as the parameter types or the return type of an extension interface. But void return type is supported.

Extension points and extensions of nested classes are not supported.