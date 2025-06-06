Boxtin implements a security sandbox via a customizable set of rules which deny access to packages, classes, or methods. The rules can be coarse-grained, fine-grained, deny by default, or allow by default. Another type of sandbox is possible by implementing a `ClassLoader` which restricts access to specific classes. This is a very coarse-grained approach, but it's attractive due to its simplicity. Unfortunately, it's both too restrictive and not fully effective.

The main problem is that any class which has even a single sensitive operation must be wholly denied, which can be too restrictive. Some examples:

- `java.lang.System` - This class contains many sensitive operations, but it also contains safe and useful methods like `arraycopy` and `currentTimeMillis`. Substitutions are possible, but they can be a bit cumbersome to use.
- `java.lang.Integer` - This class allows accessing system properties (as do a few others), but denying access to the entire `Integer` class is extremely restrictive, especially when considering autoboxing.
- `java.util.Locale` - This class supports setting the JVM default locale, which can be prevented by denying access to the class. But doing this makes it impossible for a plugin to perform any localization without going through its host environment.

One particular sensitive operation which should always be denied is accessing arbitrary `ClassLoader` resources. Simply denying access to the `ClassLoader` class is impossible, and so the next best thing is to make it impossible to obtain `ClassLoader` instances in the first place. The following is a subset of classes which support this, and so they would need to be denied instead:

- `java.lang.Module` - Class loaders can be obtained from the `getClassLoader` method. Denying access to the entire class might be acceptable, considering that direct interaction with `Module` instances is uncommon.
- `java.lang.Thread` - Class loaders can be obtained from the `getContextClassLoader` method. Denying access to the entire class might be useful regardless, but this would also deny access to safe methods like `sleep`, `yield`, `interrupted`, and `getUncaughtExceptionHandler`.
- `java.lang.Class` - Class loaders can be obtained from the `getClassLoader` method. Denying access to the `Class` class is extremely aggressive, and by doing so, the many features which depend on `Class` instances will be effectively denied too.

The JDK is designed such that sensitive operations are mixed into classes which provide safe and sometimes necessary operations. Had the JDK been designed differently, then a class loader based sandbox might work. It wouldn't likely work for external libraries, because they
are unlikely to have separated sensitive operations. Even with a better designed JDK, a class loader based sandbox wouldn't be very good at supporting anything other than the JDK. This is a similar problem that the original security manager had, because it placed the burden of designing for security in the hands of the external library rather than the application consuming it.

It should be noted that a class loader based design can be used in conjunction with Boxtin, if so desired. The class loader could provide most of the coarse-grained access checks, but the necessary fine-grained checks would be performed by Boxtin.


