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

An important thing to note is that we don't call [build](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/TUIModule.Builder.html#build()) on the children; instead, they take their children in as builders and the scheduler handles building them for us at runtime. This reduces verbosity and makes reactive user interactions easier (see [this](https://github.com/Caleb-Leavell/Jatui/wiki/Worked-Example-3:-Rect-Toy) for a concrete example).

## The Primitive Modules

### ApplicationModule
An `ApplicationModule` is the root of most Jatui TUIs. It has three main jobs:
1. Provide an entry-point, or [`home`](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/ApplicationModule.Builder.html#home(com.calebleavell.jatui.modules.TUIModule.Builder)), of the TUI
2. Store application state while the TUI is running
3. Provide an exit-point, or [`onExit`](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/ApplicationModule.Builder.html#home(com.calebleavell.jatui.modules.TUIModule.Builder)), after the main TUI is finished.

#### [`home`](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/ApplicationModule.Builder.html#home(com.calebleavell.jatui.modules.TUIModule.Builder)) and [`onExit`](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/ApplicationModule.Builder.html#home(com.calebleavell.jatui.modules.TUIModule.Builder))
The `home` and `onExit` are the first and last modules to run in the TUI. By default, the `home` module is **empty**, and the `onExit` module is a `TextModule` that displays a gray-ish "Exiting..." message (You can view the current implementation of the default `onExit` [here](https://github.com/Caleb-Leavell/Jatui/blob/main/src/main/java/com/calebleavell/jatui/modules/ApplicationModule.java#L40)). 

Since `ApplicationModule` is usually built before anything else is created (since other modules need to reference it, like the [FunctionModule](https://github.com/Caleb-Leavell/Jatui/wiki/Modules#textinputmodule)), `home` and `onExit` can be set in both the builder and the built module.

Example:

```java
ApplicationModule app = ApplicationModule.builder("app")
        .home(TextModule.builder("home1", "Home 1"))
        .build();

         // note that we don't explicitly set onExit;
         // we'll use the default

app.start();

System.out.println("\n===\n");

app.setHome(TextModule.builder("home2", "Home 2"));
app.setOnExit(TextModule.builder("onExit2", "Exiting Home 2..."));

app.start();
```

Output:
```
Home 1
Exiting...

===

Home 2
Exiting Home 2...
```

One important thing to note is that when we set the home of our app, it automatically sets the `application`, `printStream`, `scanner`, and `enableAnsi` of the home and its children based on the app's settings (it does not set ansi). This behavior *can* be customized; we'll talk more about this [later](https://github.com/Caleb-Leavell/Jatui/wiki/Builders-and-Properties).

#### Application State

Application state is stored in a `Map<String, Object>` and is referred to as the `inputMap` since the majority of shared state will involve user input in some way. Note that any runtime value that needs to be shared across modules can be stored here; it doesn't just need to be user input!

Normally, application state is set directly by modules (e.g., what a [FunctionModule ](https://github.com/Caleb-Leavell/Jatui/wiki/Modules#functionmodule) returns). When they do this, they call the `updateInput` method. You can directly update the value a module stores in the application state by calling [`updateInput`](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/ApplicationModule.html#updateInput(com.calebleavell.jatui.modules.TUIModule,java.lang.Object)):

```java
// we configure this text module to display whatever is stored in "my-state"
TextModule.Builder displayVal = TextModule.builder("display-val", "my-state")
        .outputType(DISPLAY_APP_STATE);

ApplicationModule app = ApplicationModule.builder("app").build();

app.setHome(
    FunctionModule.builder("my-state", () -> "initial") // this sets the initial value
        .addChildren(
                displayVal,
                FunctionModule.builder("update-state", () -> {
                    app.updateInput("my-state", "updated"); // this updates the value

                    
                    // we don't specify a return value
                    // so the "update-state" slot is left as null
                }),
                displayVal
        )
);

app.start();

```
Output:
```
initial
updated
Exiting...
```
<br>

If we need to update state without it being tied to a module, we call [`forceUpdateinput`](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/ApplicationModule.html#forceUpdateInput(java.lang.String,java.lang.Object)):

```java
// we configure this text module to display whatever is stored in "my-state"
TextModule.Builder displayVal = TextModule.builder("display-val", "my-state")
        .outputType(DISPLAY_APP_STATE);

ApplicationModule app = ApplicationModule.builder("app").build();

app.setHome(
        FunctionModule.builder("update-state", () -> {
            app.forceUpdateInput("my-state", "my-state value");
        }).addChild(displayVal)
);

app.start();
```
<br>

To retrieve application state, we use the [`getInput`](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/ApplicationModule.html#getInput(java.lang.String)) method. If we know what type is being stored (e.g., an integer), we can call:
```java
app.getInput("my-state", Integer.class)
```

Then the app will return the value, if it exists and is an integer (otherwise, it returns null!). If we don't want a null value, we can specify a [default value](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/ApplicationModule.html#getInputOrDefault(java.lang.String,java.lang.Class,java.lang.Object)):

```java
app.getInputOrDefault("my-state", Integer.class, 5) // returns 5 if there is no valid input to return
```

<br>

### TextModule
A [`TextModule`](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/TextModule.html) does exactly what it says: it writes text!

A `TextModule` exposes three important properties:

1. `text`
2. `printNewLine`
3. `outputType`

#### [`text`](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/TextModule.Builder.html#text(java.lang.String))

The `text` property determines the text that the module outputs. Its behavior changes depending on the configured `outputType` (see [below](https://github.com/Caleb-Leavell/Jatui/wiki/Modules/_edit#outputtype)).

Example:
```java
TextModule.Builder myText = TextModule.builder("my-text", "Hello, World!"); // required initial setting
myText.build().start();

myText.text("Updated Text"); // optional updating
myText.build().start();
```
Output:
```
Hello, World!
Updated Text
```

#### [`printNewLine`](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/TextModule.Builder.html#printNewLine(boolean))
The `printNewLine` property simply flags whether the module should print a `\n` (or OS-equivalent) after writing the rest of the text. This is **true** by default.

Example:
```java
TextModule.Builder myText = TextModule.builder("my-text", "new line example");

myText.build().start();

// this does nothing since
// it's true by default
myText.printNewLine(true);
myText.build().start();

myText.printNewLine(false);
myText.build().start();
myText.build().start();
```

Output:
```
new line example
new line example
new line examplenew line example
```

#### [`outputType`](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/TextModule.Builder.html#outputType(com.calebleavell.jatui.modules.TextModule.OutputType))
The `outputType` property determines what the `TextModule` does with the `text` property. There are currently two types of output types:

1. Display Text (default): This has the same behavior as [above](https://github.com/Caleb-Leavell/Jatui/wiki/Modules/_edit#text); it simply prints whatever is in the `text` field.

2. Display App State: We discussed [above](https://github.com/Caleb-Leavell/Jatui/wiki/Modules/_edit#applicationmodule) about how to store application state (e.g., user input). This output type prints the [`toString`](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html#toString--) of whatever is stored at the location passed to the `text` field.

Example:
```java
ApplicationModule app = ApplicationModule.builder("app").build();
app.forceUpdateInput("my-state", 5);

app.setHome(
        TextModule.builder("display-state", "my-state")
                .outputType(DISPLAY_APP_STATE)
);

app.start();
```
Output:
```
5
Exiting...
```

### TextInputModule

### FunctionModule

### ContainerModule

## Example

*Next:* [Builders and Properties](https://github.com/Caleb-Leavell/Jatui/wiki/Builders-and-Properties)