# Interface Proxying
Externalized Properties works by creating proxies from interfaces via Java's Dynamic Proxy feature. 
Basically, the library uses the interface as kind of a facade that encapsulates property resolution and other features.  

> Example interface:
```java
public interface ApplicationProperties {
    @ExternalizedProperty("DATABASE_URL")
    String databaseUrl();

    @ExternalizedProperty("DATABASE_DRIVER")
    String databaseDriver();
}
```

The interface methods (_for our purposes we'll call them **property methods**_) will be tell how Externalized Properties will behave.  
  
To tell Externalized Properties what property needs to be resolved, the property methods need to be annotated with the `@ExternalizedProperty` annotation.

The property method's return type are also provides important information for Externalized Properties to know whether the resolved property value should go through [Property Conversion](#property-conversion) or not. By default, only `String`s are supported but this can be customized (see [Property Conversion](#property-conversion)).

## Proxy Construction
To be able to create proxies, an instance of `ExternalizedProperties` is needed:
```java
// Configure with default resolvers which resolves from system properties and/or environment variables.
ExternalizedProperties externalizedProperties = 
    ExternalizedProperties.builder()
        .withDefaultResolvers() // Register default resolvers.
        .resolvers(...) // Register custom resolvers.
        .withDefaultConversionHandlers() // Register default conversion handlers
        .conversionHandlers(...) // Register custom conversion handlers
        .build();
```
Once an `ExternaliedProperties` instance is available, proxies can now be created through it:
```java
// Configure with default resolvers which resolves from system properties and/or environment variables.
ExternalizedProperties externalizedProperties = getExternalizedProperties();

// Proxied interface.
ApplicationProperties appProps = externalizedProperties.initialize(ApplicationProperties.class);
``` 

# Property Resolution
For Externalized Properties to know which property to resolve for property methods, it has to be annotated with the `@ExternalizedProperty` annotation and set its value attribute with the name of property.

Externalized Properties provides ways to customize how it does its property resolution. This is achieved via `ExternalizedPropertyResolver`s. 

There are a number of resolvers out-of-the-box but anyone is free to implement resolvers of their own (for example, a resolver to resolve properties from a custom configuration server/database).

## ExternalizedPropertyResolver Out-of-the-Box:
- [System Property Resolver](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/resolvers/SystemPropertyResolver.java) - resolves properties Java's system properties.
- [Environment Variable Property Resolver](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/resolvers/EnvironmentVariablePropertyResolver.java) - resolves properties from environment variables.
- [Map Property Resolver](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/resolvers/MapPropertyResolver.java) - resolves properties from a given Map/Properties.

### There are also some built-in resolver decorators to enhance other resolvers:
- [Composite Property Resolver](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/resolvers/CompositePropertyResolver.java) - enables composition of multiple resolvers.
- [Caching Property Resolver](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/resolvers/CachingPropertyResolver.java) - enables caching of resolved properties.

## Resolver Registration
Externalized Properties provides a way to register a set of resolvers during construction. 

> `withDefaultResolvers` is a convenient way to register a default set of resolves which include [SystemPropertyResolver](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/resolvers/SystemPropertyResolver.java) and [EnvironmentVariablePropertyResolver](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/resolvers/EnvironmentVariablePropertyResolver.java).

```java
ExternalizedProperties externalizedProperties = 
    ExternalizedProperties.builder()
        .withDefaultResolvers() // Register default resolvers
        .resolvers(...) // Register custom resolvers
        .build();

// Proxied interface.
ApplicationProperties appProps = externalizedProperties.initialize(ApplicationProperties.class);

// Start resolving properties.
String databaseUrl = appProps.databaseUrl();
```

# Property Conversion
By default, Externalized Properties only support `String` properties. This can be enhanced by via `ResolvedPropertyConversionHandler`s.

If a property method declares a return type that is not `String` e.g.
```java
public interface IntegerProperties {
    @ExternalizedProperties("THREAD_POOL_SIZE")
    int threadPoolSize();

    @ExternalizedProperties("VALID_NUMBERS")
    List<Integer> validNumbers();
}
```
Externalized Properties will through the registered conversion handlers and try to convert the property to the expected type. 

There are a number out-of-the-box and again, anyone is free to implement conversion handlers of their own.

## ResolvedPropertyConversionHandler Out-of-the-Box:
- [Default Property Conversion Handler](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/conversion/handlers/DefaultPropertyConversionHandler.java)
  - Delegates to the following conversion handlers:
    - [Primitive Property Conversion Handler](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/conversion/handlers/PrimitivePropertyConversionHandler.java)
    - [List Property Conversion Handler](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/conversion/handlers/ListPropertyConversionHandler.java)
    - [Array Property Conversion Handler](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/conversion/handlers/ArrayPropertyConversionHandler.java)
    - [Optional Property Conversion Handler](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/conversion/handlers/OptionalPropertyConversionHandler.java)
- [Primitive Conversion Handler]
  - Delegates to the following conversion handlers:
    - [Integer Property Conversion Handler](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/conversion/handlers/IntegerPropertyConversionHandler.java)
    - [Long Property Conversion Handler](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/conversion/handlers/LongPropertyConversionHandler.java)
    - [Double Property Conversion Handler](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/conversion/handlers/DoublePropertyConversionHandler.java)
    - [Float Property Conversion Handler](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/conversion/handlers/FloatPropertyConversionHandler.java)
- [Integer Property Conversion Handler](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/conversion/handlers/IntegerPropertyConversionHandler.java) - converts properties to an int/Integer.
- [Long Property Conversion Handler](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/conversion/handlers/LongPropertyConversionHandler.java) - converts properties to a long/Long.
- [Double Property Conversion Handler](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/conversion/handlers/DoublePropertyConversionHandler.java) - converts properties to a double/Double.
- [Float Property Conversion Handler](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/conversion/handlers/FloatPropertyConversionHandler.java) - converts properties to a float/Float.
- [List Property Conversion Handler](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/conversion/handlers/ListPropertyConversionHandler.java) - converts properties to a List/Collection.
- [Array Property Conversion Handler](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/conversion/handlers/ArrayPropertyConversionHandler.java) - converts properties to an array.
- [Optional Property Conversion Handler](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/conversion/handlers/OptionalPropertyConversionHandler.java) - converts properties to an Optional.
- [Enum Property Conversion Handler](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/conversion/handlers/EnumPropertyConversionHandler.java) - converts properties to a specified enum class.

## Conversion Handler Registration

> `withDefaultConversionHandlers` is a convenient way to register a default set of conversion handlers which are all contained in [DefaultPropertyConversionHandler](https://github.com/jeyjeyemem/externalized-properties/blob/add-externalizedproperties-builder-default-methods/core/src/main/java/io/github/jeyjeyemem/externalizedproperties/core/conversion/handlers/DefaultPropertyConversionHandler.java).

```java
ExternalizedProperties externalizedProperties = 
    ExternalizedProperties.builder()
        .withDefaultConversionHandlers() // Register default conversion handlers
        .conversionHandlers(...) // Register custom conversion handlers
        .build();

// Proxied interface.
IntegerProperties intProps = externalizedProperties.initialize(IntegerProperties.class);

// Thread pool size property is converted to an int.
int threadPoolSize = intProps.threadPoolSize();
```
