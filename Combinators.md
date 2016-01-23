Continue with the example we talked about in the [wiki home page](Home).

```java
public interface BuyQuantityLimit {
    Integer getQuantity(Context context, Merchandise merchandise, User buyer);
}

class DefaultBuyQuantity implements BuyQuantityLimit {
    public Integer getQuantity(Context context, Merchandise merchandise, User buyer) {
        return Integer.MAX_VALUE;
    }
}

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

# Extension Combinator

If we want the whole combinator tree to do anything real, it relies on this extension combinator to do any real work. Because all the real work are done by extensions. This combinator wraps an extension, so it becomes a combinator.

```kotlin
ExtensionPointBuilder(BuyQuantityLimit::class.java).apply {
    tree = extOfClass(DefaultBuyQuantity::class.java)
}.buildAndRegister()

val buyQuantityLimit = YanwteContainer.getExtensionPointByClass(BuyQuantityLimit::class.java)!!
val quantity = buyQuantityLimit.getQuantity(context, merchandise, buyer)
println(quantity)
```

This will print the default quantity value.

# Empty Combinator

This combinator does nothing but return null on any input.

```kotlin
ExtensionPointBuilder(BuyQuantityLimit::class.java).apply {
    tree = empty()
}.buildAndRegister()
```

# Chain Combinator

The chain combinator defines the relationship between the two extensions to be mutually exclusive. If one returns a non-null value, the other can't. *Note*, the chain combinator has the effect of short-circuit, meaning if one combinator returns non-null, all the combinators that appear after it won't get executed. So, order matters.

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
new ExtensionPointBuilder(BuyQuantityLimit.class) {{
    setTree(chain(
            extOfClass(BuyQuantityFromService.class),
            extOfClass(DefaultBuyQuantity.class)
    ));
}}.buildAndRegister();

BuyQuantityLimit buyQuantityLimit = YanwteContainer.INSTANCE.getExtensionPointByClass(BuyQuantityLimit.class);
int quantity = buyQuantityLimit.getQuantity(context, merchandise, buyer);
```

If `BuyQuantityLimitFromService` returns a non-null value, `buyQuantityLimit` returns that value. If `BuyQuantityLimitFromService` returns null, `buyQuantityLimit` returns the value returned by `DefaultBuyQuantity`.

Let me try to express this more formally (without using math), a chain combinator passes the input to its sub node sequentially. If one sub node returns a non-null value, the chain combinator returns that value and stops executing the subsequent sub nodes. If all sub nodes return null, then the chain combinator returns null.

# MapReduce Combinator

A map reduce combinator passes the input to each sub nodes sequentially, and reduces (by calling [reducer]) those outputs returned by the sub nodes to a single output, and returns that output.

```kotlin
ExtensionPointBuilder(BuyQuantityLimit::class.java).apply {
    tree = mapReduce<Integer?>(listOf(
            extOfClass(BuyQuantityFromService::class.java),
            extOfClass(DefaultBuyQuantity::class.java)
    )) { outputs ->
        outputs.filter { it != null }.minBy { it!!.toInt() }
    }
}.buildAndRegister()
```

The above Kotlin code demonstrates how to use a map reduce combinator. *Note* the generic type `Integer?` annotated after `mapReduce`. The reason it can be null is that we define the interface in Java, every extension can return null. And `null` in Yanwte has a special meaning. If an extension returns null, it means it cannot handle the current input, leave it to other extensions, it doesn't care.

The equivalent Java version is relatively verbose.

```java
new ExtensionPointBuilder<BuyQuantityLimit>(BuyQuantityLimit.class) {{
    setTree(mapReduce(
            Lists.newArrayList(
                    extOfClass(BuyQuantityFromService.class),
                    extOfClass(DefaultBuyQuantity.class)
            ), new Function1<List<?>, Object>() {
                @Override
                public Object invoke(List<?> outputs) {
                    int sum = 0;
                    for (Object output : outputs) {
                        if (output != null) {
                            sum += (int) output;
                        }
                    }
                    return sum;
                }
            })
    );
}}.buildAndRegister();
```