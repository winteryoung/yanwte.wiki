# How to Write Your Custom Combinators

If you use Kotlin, use Kotlin's extension method to extend `ExtensionPointProvider` class, add combinator methods to it. If you use Java, define an utility class and put your combinators there. You can static import them when you use `ExtensionPointProvider`. Kotlin example is given.

Suppose Yanwte doesn't have the chain combinator, let's define it ourselves.

```kotlin
internal class ChainCombinator(
        extensionPointName: String,
        nodes: List<Combinator>
) : Combinator(extensionPointName, nodes, "mutex") {
    override fun invokeImpl(input: ExtensionPointInput): ExtensionPointOutput {
        for (node in nodes) {
            val (output) = node(input)
            if (output != null) {
                return ExtensionPointOutput(output)
            }
        }

        return ExtensionPointOutput.empty
    }
}
```

What you need to do now is to add a synatx sugar method to `ExtensionPointProvider`.

```kotlin
fun ExtensionPointProvider.chain(vararg nodes: Combinator): Combinator =
    ChainCombinator(extensionPointName, nodes.toList())
```

It's done.

If you use Java, the previous step should be defining the `chain` method as a static method in a utility class. Then `static import` that method when you use it.