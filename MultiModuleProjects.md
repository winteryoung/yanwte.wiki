# Multi-module Projects

If your project contains multiple modules (jars), then probably, the extension point interfaces, providers, extensions are all in different modules, and the module your providers in, may not be able to reference the classes from the module where your extensions are in.

## Single Class Loader

Let's see an example. Suppose the providers are in core module. The extensions are in plugin module. This plugin module is loaded by the thread context class loader at runtime. This is the same class loader that loads the core module. Now, since core module cannot reference plugin module directly. We have to reference the extensions using class names (strings), instead of classes.

```kotlin
interface TestExtensionPoint {
    fun foo(testData: TestData): String?
}

class TestExtensionPointProvider : ExtensionPointProvider() {
    override fun tree(): Combinator {
        return chain(
                extOfClassName("com.test.plugin.extspace1.TestExtension1"),
                extOfClassName("com.test.plugin.extspace2.TestExtension2")
        )
    }
}
```

# Multiple Class Loaders

If the extensions and the providers are loaded by different class loaders. We need to provide a custom implementation of `YanwtePlugin`.  It just has one method to implement:

```kotlin
/**
 * Get extension by name.
 */
fun getExtensionByName(extensionName: String): Any?
```

The extension name is the class name of an extension. After defining your Yanwte plugin implementation, register it.

```kotlin
YanwtePlugin.registerPlugin(yourCustomYanwtePlugin, basePackageName)
```

The base package name specifies that the classes matching the given base package name, will be loaded by your custom Yanwte plugin. That way, Yanwte knows which Yanwte plugin to use on loading an extension class.

You may reference the code in yanwte-spring to see how to do it.