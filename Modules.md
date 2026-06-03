## A Modular Approach to TUIs
Why might we want to modularize TUI development? Similarly to other declarative UI libraries, a modular UI framework allows for organized, dynamic, reusable units that can be run, edited, or copied as needed. Not only can this accelerate development, but it often makes code significantly more readable as well.

## The TUIModule

At the core of Jatui is the [TUIModule](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/TUIModule.html). Every TUIModule has the following immutable properties:
- `name` (the identifier of the module; should be unique!)
- `application` (the [ApplicationModule](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/ApplicationModule.html) orchestrating the TUI).
- `scanner` (to read input from)
- `printStream` (to write output to)
- `ansi` (to determine the styling of the module)
- `enableAnsi` (a flag that says whether the styling should be applied)

Additionally, every TUIModule has a list of `children` modules that are executed sequentially after the parent finishes. This fundamentally makes a Jatui TUI a [Directed Graph](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/core/DirectedGraphNode.html) of modules. 

## Creating and Running a TUIModule

To create a TUIModule, we use the corresponding [Builder](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/TextInputModule.Builder.html) (we'll talk more about Builders in the [next section](https://github.com/Caleb-Leavell/Jatui/wiki/Builders-and-Properties)). Let's build and run a simple TextModule that displays "Hello, World!" 

```java
TextModule helloWorld = TextModule.builder("hello-world", "Hello, World!").build();
helloWorld.start();
```
 
Every module we create will need a **unique name** that's used for referencing at runtime (it even allows forward referencing in some cases!), as well as any other fields needed by the module type (the display text, in this case).
Note that this example worked without an [ApplicationModule](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/ApplicationModule.html)! More on this later.

Next, let's add a couple children to this module. We'll use the [addChildren ](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/TUIModule.Builder.html#addChildren(com.calebleavell.jatui.modules.TUIModule.Builder...)) method:

```java
TextModule helloWorld = TextModule.builder("hello-world", "Hello, World!")
        .addChildren(
                TextModule.builder("child-1", "This is a child."),
                TextModule.builder("child-2", "This is the second child!")
        )
        .build();

helloWorld.start();
```

Output:
```
Hello, World!
This is a child.
This is the second child!
```

An important thing to note is that we don't call [build](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/TUIModule.Builder.html#build()) on the children; when modules are being built, they take them in as builders and the scheduler handles building them for us at runtime. This reduces verbosity and makes reactive user interactions easier (see [this](https://github.com/Caleb-Leavell/Jatui/wiki/Worked-Example-3:-Rect-Toy) for a concrete example).

## The Primitive Modules

### TextModule

### TextInputModule

### FunctionModule

### ApplicationModule

### ContainerModule

## Example

*Next:* [Builders and Properties](https://github.com/Caleb-Leavell/Jatui/wiki/Builders-and-Properties)