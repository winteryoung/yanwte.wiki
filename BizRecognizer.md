# BizRecognizer

In business applications, often we need to identify if the given domain object satisfies a certain business requirement. That requirement is often the business identity. For example, given a domain object order, we see if the order is a Kindle book. If it is, we say the order has the business identity of Kindle book. This process is called biz recognization. Suppose you have an extension space (a Java package) indicating the business Kindle book. There are multiple extensions in it. They all require that the order is a Kindle book.

```kotlin
class BizRecognizer : YanwteBizRecognizer {
    override fun recognizes(domainObject: Any): Boolean {
        return when(domainObject) {
            is Order -> {
                domainObject.isKindleBook
            }
            else -> {
                false
            }
        }
    }
}
```

Place this class in your package. Next in the extensions, you no longer need to see if the order is a Kindle book.

```kotlin
class KindleBookBuyQuantityLimit implements BuyQuantityLimit {
    @Override
    fun getBuyQuantityLimit(order: Order): Integer {
        return 1 as Integer // Since it must be a Kindle book, we just return the result
    }
}
```