In the context of Boxtin, a plugin is a software component which runs in a host environment, constrained by a customizable [sandbox](https://en.wikipedia.org/wiki/Sandbox_(computer_security)). Here are some examples:

### Applets

Java applets were the first kind of Java plugin which required a sandbox, allowing Java code to securely run in a browser. Basic applets are constrained to only show simple animations, but additional capabilities can be offered by the applet context, an object which is passed to the applet when it loads.

The original Java security manager didn't rely on a capabilities based design, but instead the entire JDK API was available, with restrictions based on protection domains. A proper design with Boxtin would start with a baseline set of very restricted rules, and the context would provide additional capabilities. This means that if an applet wished to open a local file, it would ask the context to open the file on its behalf. The context implementation is free to perform whatever file path checks it wants, and it can also perform [chroot-style](https://en.wikipedia.org/wiki/Chroot) path transformations.

### Libraries

Any third-party library linked to an application can be considered a plugin. For example, if a library provides additional collections classes, there's no reason for it to be opening sockets or loading native code. The [`java.base`](https://cojen.github.io/Boxtin/javadoc/org.cojen.boxtin/org/cojen/boxtin/RulesApplier.html#java_base()) rules are sufficient for limiting the actions of most utility libraries.

Although preferred, it's not strictly necessary that libraries be associated with modules. Any libraries loaded from the class path will have an unnamed module, and the controller should select a safe default set of rules for unnamed modules. If the library is trusted and needs to open sockets, then it needs to be associated with a module in order for the controller to identify it.

### Build systems

A build system primarily runs trusted code for compiling a project and creating build artifacts. The build system may also support plugins for supporting build customization, but unit tests should also be considered to be plugins. The unit tests should be loaded with a separate `ClassLoader`, which will in turn have a unique unnamed module. By default, the controller selects the safest set of rules to run untrusted unit tests. If the tests fail as a result of this, the user can configure the local project settings to permit additional operations as needed. This would be a feature of the build system and not Boxtin itself.

### Microservices

Although microservices are typically launched by separate JVMs, a more efficient approach would support multiple microservices within a shared JVM. Each microservice is considered a plugin, and each could have its own sandbox. The sandbox would most likely allow opening of arbitrary sockets, but access to the local file system could be restricted to specific paths.

A microservice architecture which relies on Boxtin for security isn't a substitute for a container or VM, and so the only services allowed to run in the host environment should already be trusted to some extent. If a service is consuming too many resources (memory, CPU), there's no convenient way to stop it. The host environment would need to migrate all the well-behaved services to other hosts, and then it could kill the process which is running the misbehaving service.

### Application launchers

A main class passed to the Java launcher could be considered to be a plugin. When running an application for the first time, it might be desirable to run it with a restricted set of rules to limit damage. The simplest thing is to launch the application with `-javaagent:Boxtin.jar=default` and see what breaks.

Although outside the scope of the core Boxtin project, it's possible to design a general-purpose Java launcher (possibly run from a GUI) which allows for rules to be configured on an application basis. It would fulfill a similar role to [Java Web Start](https://en.wikipedia.org/wiki/Java_Web_Start), except it could be much more flexible.

## Designing a plugin framework

Boxtin doesn't implement a plugin framework, but here are some guidelines for designing a framework that uses Boxtin for security.

### Recommendations 

To prevent the security system from being bypassed, a few Java command-line options should be specified for extra safety.

```
  java --class-path= -XX:+DisableAttachMechanism --illegal-native-access=deny --finalization=disabled -XX:+ExitOnOutOfMemoryError
```

Classes loaded from the class path aren't associated with named modules, and so they cannot have any associated target rules defined. Modules which have potentially restrictable operations must be loaded from the module path. To ensure that no modules are loaded incorrectly, specify an empty class path as shown above.

The Java Attach API supports dynamic loading of agents, which creates a potential security risk because classes can be redefined to remove the Boxtin security checks. Although access to the [`jdk.attach`](https://docs.oracle.com/en/java/javase/26/docs/api/jdk.attach/module-summary.html) module should be denied by Boxtin, explicitly denying it with `-XX:+DisableAttachMechanism` is still recommended. See also [JEP 451](https://openjdk.org/jeps/451).

Boxtin rules should prevent loading native code or calling restricted [FFM](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/foreign/package-summary.html) methods, but the `--illegal-native-access=deny` option ensures that access is denied by default. Access might be disabled by default in a future version of Java. See also [JEP 472](https://openjdk.org/jeps/472).

Finalization is deprecated for removal, but it's still enabled by default. The `--finalization=disabled` option should be specified to prevent security vulnerabilities caused by subclassing. See the "Security vulnerabilities" section of [JEP 421](https://openjdk.org/jeps/421).

A future version of Java should support [integrity by default](https://openjdk.org/jeps/8305968), at which point the recommended options (other than class path) won't need to be explicitly specified.

When an `OutOfMemoryError` is thrown, internal data structures can become corrupt, which can lead to security checks being disabled. To be on the safe side, always exit the JVM using `-XX:+ExitOnOutOfMemoryError` instead of allowing the application to continue running in a non-deterministic state.

### Isolation

Plugins must be loaded from a `ClassLoader` which is distinct from all others. This is necessary for identifying which classes require Boxtin rules to be applied. Each `ClassLoader` has its own associated unnamed module, and rules are selected by module. Ideally, each plugin should have its own `ClassLoader` which isn't shared by the other plugins. This extra degree of isolation makes it possible for each plugin to have distinct rules, and it helps with monitoring.

Although the host environment [controller](https://cojen.github.io/Boxtin/javadoc/org.cojen.boxtin/org/cojen/boxtin/Controller.html) can be loaded on the command line, doing so offers less control over how plugins are registered. Instead, Boxtin should be loaded with just `-javaagent:Boxtin.jar`, and the host environment should [activate](https://cojen.github.io/Boxtin/javadoc/org.cojen.boxtin/org/cojen/boxtin/SecurityAgent.html#activate(org.cojen.boxtin.Controller)) it shortly after it launches. With a direct reference to the `Controller`, the host environment can map the unnamed modules used by each plugin to its associated rules.

It's critical that the `activate` method is called before any plugins are loaded. Plugins which are loaded beforehand won't have security transformations applied to them, and thus they'll have unrestricted access. These plugins won't be transformed even after `activate` is called, and so they'll permanently have unrestricted access. Although retransforming the plugin classes after controller activation is doable, it would be pointless from a security standpoint, because the plugins could have already caused harm.

### Base rules

For simplicity, the plugin rules should start with a common set of base rules, and additional rules can be allowed or denied as needed. The [java.base](https://cojen.github.io/Boxtin/javadoc/org.cojen.boxtin/org/cojen/boxtin/RulesApplier.html#java_base()) rules are intended to serve as a good initial set. It allows all the safe features of the `java.base` module, and nothing else.

Additional modules, like `java.desktop` aren't allowed, and so plugins won't be able to create or interact with Swing applications. Future versions of Boxtin might support predefined appliers for allowing access to additional modules, but in the meantime, they must be defined explicitly for the host environment. Care must be taken when deciding which features should be allowed. The `java.beans` package is especially dangerous, because it provides reflection features and arbitrary [statement execution](https://docs.oracle.com/en/java/javase/27/docs/api/java.desktop/java/beans/Statement.html). Many of the classes in this package provide this capability, directly or indirectly.

### Dynamic rules

Boxtin performs class transformations, and it doesn't support a convenient way of changing rules dynamically. If a plugin starts with an initially restricted set of rules, granting more access later generally requires that the plugin be reloaded. This might require restarting the host environment if it doesn't support reloading plugins directly.

Some degree of dynamic rule support is possible by making use of [checked](https://cojen.github.io/Boxtin/javadoc/org.cojen.boxtin/org/cojen/boxtin/DenyAction.html#check(java.lang.invoke.MethodHandleInfo)) actions, but this requires more complex configuration, and so it should be used sparingly.

In general, it might not be possible to support dynamic rules in all cases. If a plugin starts with a restricted set of rules, it might initialize itself to a permanently broken state as a result of a deny action. Forcing the plugin to become "unstuck" might require that it be reloaded anyhow.

### Capabilities

One approach for a plugin framework is to have an extremely limited set of operations be allowed by default. Additional capabilities can only be granted by a context object which is provided to the plugin. With such a design the host environment has more control, and so it can be less susceptible to security vulnerabilities.

With a capabilities based design, access is fully denied to classes like `FileInputStream` and `Socket`. If a plugin wishes to open a file or socket, it must ask the context, and if allowed, it returns appropriate object for performing the operation. For reading files, the plugin might receive what looks to be a regular `InputStream`. For supporting sockets, a special interface might be used instead of `Socket`, named something like `PluginSocket` or `NetworkConnection`.

### Monitoring

Boxtin cannot prevent plugins from consuming too much memory or CPU load, but a host environment should consider having a means to monitor and disable misbehaving plugins. The simplest approach is to use the [Flight Recorder](https://docs.oracle.com/en/java/javase/26/docs/api/jdk.jfr/module-summary.html) API for periodically sampling memory allocations and CPU load. The recorded events provide access to stack traces, which in turn provide access to the offending class loaders. If each plugin is associated with a unique `ClassLoader`, then the offending plugin can be identified by it.

> Note: If the `-XX:+DisableAttachMechanism` option is specified, it might need to be removed in order to enable the Flight Recorder.

The default `java.base` rules allow plugins to define their own `ClassLoaders`, and so a host environment which is monitoring for misbehaving plugins should consider denying this feature. The plugin context might provide a capability for creating class loaders, which can ensure that they're properly registered and follow the parent delegation model.

### Standard I/O streams

Boxtin doesn't support denying access to fields, and so plugins can access the  `System.out`, `err`, and `in` fields. The host environment should replace these streams by calling the `System.setOut`, `setErr`, and `setIn` methods. The implementations can simply deny access for all, or they can obtain the current caller for supporting redirection. Note that the [`getCallerClass`](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/StackWalker.html#getCallerClass()) method drops hidden classes, and so it shouldn't be used. Here's an alternative approach:

```java
import java.util.EnumSet;

public final class FindCaller {
    private static final StackWalker WALKER;
    
    static {
        WALKER = StackWalker.getInstance
            (EnumSet.of(StackWalker.Option.DROP_METHOD_INFO,
                        StackWalker.Option.RETAIN_CLASS_REFERENCE,
                        StackWalker.Option.SHOW_HIDDEN_FRAMES));
    }

    /**
     * Gets the {@code Class} object of the caller who invoked the method that invoked {@code
     * getCallerClass}. Unlike {@link StackWalker#getCallerClass}, this method doesn't skip
     * hidden frames.
     *
     * <p>All stack frames in the base module are skipped, because {@code MethodHandles} are
     * defined in the base module and can be used to hide the caller activity. In particular,
     * {@code MethodHandles.Lookup.findConstructor} allows an object to be constructed without
     * the true caller from being exposed.
     *
     * @return null if unknown (a permission check should fail)
     */
    public static Class<?> getCallerClass() {
        return WALKER
            .walk(s -> s.map(StackWalker.StackFrame::getDeclaringClass)
                  .filter(c -> !"java.base".equals(c.getModule().getName()))
                  .skip(2).findFirst())
            .orElse(null);
    }
}
```

### Thread pools

As explained in the [README](https://github.com/cojen/Boxtin#thread-double-starting), thread pools must ensure that the plugin cannot call the `run` method of the worker threads, as this can lead to unpredictable behavior. Boxtin patches the standard thread pool classes to prevent double starts, but custom thread pool classes must prevent this explicitly.


