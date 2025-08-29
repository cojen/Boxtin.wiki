In the context of Boxtin, a plugin is a software component which runs in a host environment, constrained by a customizable [sandbox](https://en.wikipedia.org/wiki/Sandbox_(computer_security)). Here are some examples:

### Applets

Java applets were the first kind of Java plugin which required a sandbox, allowing Java code to securely run in a browser. Basic applets are constrained to only show simple animations, but additional capabilities can be offered by the applet context, an object which is passed to the applet when it loads.

The original Java security manager didn't rely on a capabilities based design, but instead the entire JDK API was available, with restrictions based on protection domains. A proper design with Boxtin would start with a baseline set of very restricted rules, and the context would provide additional capabilities. This means that if an applet wished to open a local file, it would ask the context to open the file on its behalf. The context implementation is free to perform whatever file path checks it wants, and it can also perform [chroot-style](https://en.wikipedia.org/wiki/Chroot) path transformations.

### Libraries

Any third-party library linked to an application can be considered a plugin. For example, if a library provides additional collections classes, there's no reason for it to be opening sockets or loading native code. The [`java.base`](https://cojen.github.io/Boxtin/javadoc/org.cojen.boxtin/org/cojen/boxtin/RulesApplier.html#java_base()) rules are sufficient for limiting the actions of most utility libraries.

Although preferred, it's not strictly necessary that libraries be associated with modules. Any libraries loaded from the class path will have an unnamed module, and the controller should select a safe default set of rules for unnamed modules. If the library is trusted an needs to open sockets, then it needs to be associated with a module in order for the controller to identify it.

### Build systems

A build system primarily runs trusted code for compiling a project and creating build artifacts. The build system may also support plugins for supporting build customization, but unit tests should also be considered to be plugins. The unit tests should be loaded with a separate `ClassLoader`, which will in turn have a unique unnamed module. By default, the controller selects the safest set of rules to run untrusted unit tests. If the tests fail as a result of this, the user can configure the local project settings to permit additional operations as needed. This would be a feature of the build system and not Boxtin itself.

### Microservices

Although microservices are typically launched by separate JVMs, a more efficient approach would support multiple microservices within a shared JVM. Each microservice is considered a plugin, and each could have its own sandbox. The sandbox would most likely allow opening of arbitrary sockets, but access to the local file system could be restricted to specific paths.

A microservice architecture which relies on Boxtin for security isn't a substitute for a container or VM, and so the only services allowed to run in the host environment should already be trusted to some extent. If a service is consuming too many resources (memory, CPU), there's no convenient way to stop it. The host environment would need to migrate all the well-behaved services to other hosts, and then it could kill the process which is running the misbehaving service.

### Application launchers

A main class passed to the Java launcher could be considered to be a plugin. When running an application for the first time, it might be desirable to run it with a restricted set of rules to limit damage. The simplest thing is to launch the application with `-javaagent:Boxtin.jar=default` and see what breaks.

Although outside the scope of the core Boxtin project, it's possible to design a general-purpose Java launcher (possibly run from a GUI) which allows for rules to be configured on an application basis. It would fulfill a similar role to [Java Web Start](https://en.wikipedia.org/wiki/Java_Web_Start), except it could be much more flexible.

## Designing a plugin architecture

TBD

