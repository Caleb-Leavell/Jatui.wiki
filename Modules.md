## A Modular Approach to TUIs
Why might we want to modularize TUI development? Similarly to other declarative UI libraries, a modular UI framework allows for organized, dynamic, reusable units that can be run, edited, or copied as needed. Not only can this accelerate development, but it often makes code significantly more readable as well.

The purpose of this section will be to give a simple introduction on the basic functionality of each type of module. We'll dive into more detailed behavior and common patterns in subsequent sections.

## The TUIModule

At the core of Jatui is the abstract [TUIModule](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/TUIModule.html) class. Every TUIModule has the following immutable properties:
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

#### [`home`](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/ApplicationModule.Builder.html#home(com.calebleavell.jatui.modules.TUIModule.Builder)) and [`onExit`](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/ApplicationModule.Builder.html#onExit(com.calebleavell.jatui.modules.TUIModule.Builder))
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

If we need to update state without it being tied to a module, we call [`forceUpdateInput`](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/ApplicationModule.html#forceUpdateInput(java.lang.String,java.lang.Object)):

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

<br>

### ContainerModule
So far, we've been adding modules directly to the modules they are supposed to execute after. This really isn't the best approach because when we add a module as a "child", it communicates to someone reading the code that there's something about the parent that encapsulates it. If the goal is simply to execute modules sequentially, it would be better to organize them separately.

A [`ContainerModule`](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/ContainerModule.html) is probably the simplest module: it holds other modules!

Example:
```java
        ContainerModule.Builder home = ContainerModule.builder("home")
                .addChildren(
                        TextModule.builder("hello-world", "Hello, World!"),
                        TextModule.builder("goodbye-world", "Goodbye, World!")
                );

        app.setHome(home);
        app.start();
```
Output:
```
Hello, World!
Goodbye, World!
Exiting...
```

This is useful for keeping things organized and for ensuring everything executes predictably. As we'll see below, omitting a `ContainerModule` can lead to unexpected behavior!

<br>

### TextInputModule
A [`TextInputModule`](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/TextInputModule.html) is responsible for two things:
1. Collecting input.
2. Delegating to handlers that decide what to do with that input.

#### Collecting Input
When we are building our `TextInputModule`, we need to decide what prompt to display before collecting input and where to collect the input from. The prompt is required, while the input source defaults to `System.in`.

Example:
```java
ApplicationModule app = ApplicationModule.builder("app").build();

TextInputModule.Builder in = TextInputModule.builder("input", "> ")
    .addChild(TextModule.builder("display-input", "input")
        .outputType(DISPLAY_APP_STATE));

app.setHome(in);
app.start();
```
Output:
```
> input
input
Exiting...
```

Note that we don't have to manually set the module's `application` to tell it where to send the input or read it from. This is handled automatically when we set it as the home module.

If we want to read from a specific source, we can provide our own [`Scanner`](https://docs.oracle.com/javase/8/docs/api/java/util/Scanner.html):
```java
Scanner fileScanner = new Scanner(new File("input.txt"));

ApplicationModule app = ApplicationModule.builder("app").build();

TextInputModule.Builder in = TextInputModule.builder("input", "File Content: ")
        .scanner(fileScanner)
        .addChild(TextModule.builder("display-input", "input")
                .outputType(DISPLAY_APP_STATE));

app.setHome(in);
app.start();
```
input.txt:
```
myInput
```
Output:
```
File Content: myInput
Exiting...
```

We'll discuss more about reading from and writing to default sources in the [next section](https://github.com/Caleb-Leavell/Jatui/wiki/Builders-and-Properties#builder-behavior).

#### Handling Input

A handler for a TextInputModule does three things:
1. Receives input
2. Performs an operation on the input
3. Updates some new location in application state with the result (which can be `null`)

Generally, when handling input, we want to use a [`safe handler`](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/TextInputModule.Builder.html#addSafeHandler(java.lang.String,java.util.function.Function)). If an exception is thrown while processing the input, the safe handler handles it automatically. By default, it will handle it be re-collecting input.

Let's try an example where we collect an integer from the user, attempt to parse it, and print the result from the new location:
```java
ApplicationModule app = ApplicationModule.builder("app").build();

TextInputModule.Builder in = TextInputModule.builder("input", "Input a number: ")
        .addSafeHandler("input-to-int", input -> {
            return Integer.parseInt(input);
        })
        .addChild(TextModule.builder("display-input", "input-to-int")
                .outputType(DISPLAY_APP_STATE));

app.setHome(in);
app.start();
```
Observe what it outputs. Try to see what's going wrong!
```
Input a number: not a number!
null
Error: Invalid Input
Input a number: 5
null
Exiting...
```

First, let's acknowledge the correct behavior: the input correctly re-ran when a non-integer was inputted. That's great! However, there are two issues:
1. The module that displays the input runs even when the handler fails.
2. It displays `null` instead of the parsed integer.
What's going wrong?

The problem here is we're adding the display module as a child directly of the input module. An important behavior of the `TextInputModule` is that it **always moves its handlers to be the end of the module's execution sequence.** The reason for this is that if a handler fails and re-runs a module, we want the entire input module to re-run, including children. This supports the contract that children are tightly bundled with their parents. 

As a result, children of a `TextInputModule` generally can't depend on values produced by its handlers.

Let's solve both of these issues by using a `ContainerModule`!
```java
ApplicationModule app = ApplicationModule.builder("app").build();

ContainerModule.Builder home = ContainerModule.builder("home")
.addChildren(
        TextInputModule.builder("input", "Input a number: ")
                .addSafeHandler("input-to-int", input -> {
                    return Integer.parseInt(input);
                }),
        TextModule.builder("display-input", "input-to-int")
                .outputType(DISPLAY_APP_STATE)
);

app.setHome(home);
app.start();
```
Output:
```
Input a number: not a number!
Error: Invalid Input
Input a number: 5
5
Exiting...
```

Not only does this work as intended, it's also more organized!

We can also further simplify by using a method reference:
```java
ApplicationModule app = ApplicationModule.builder("app").build();

ContainerModule.Builder home = ContainerModule.builder("home")
.addChildren(
        TextInputModule.builder("input", "Input a number: ")
                .addSafeHandler("input-to-int", Integer::parseInt),
        TextModule.builder("display-input", "input-to-int")
                .outputType(DISPLAY_APP_STATE)
);

app.setHome(home);
app.start();
```

We'll discuss working with input in more detail in a [later section](https://github.com/Caleb-Leavell/Jatui/wiki/Input-and-Application-State).

<br>

### FunctionModule

A [`FunctionModule`](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/FunctionModule.html) is a Module that allows custom behavior to be inserted into the application. In fact, it's the underlying primitive that powers the handlers of a `TextInputModule`!

A `FunctionModule` is effectively a [`Supplier`](https://docs.oracle.com/javase/8/docs/api/java/util/function/Supplier.html) that is wrapped by a module. Recall that the `inputMap` of an `ApplicationModule` stores generic `Object` objects. This means that we can return anything from a `FunctionModule`.

We specify the behavior of the module when creating its builder.

Example:
```java
ApplicationModule app = ApplicationModule.builder("app").build();

ContainerModule.Builder home = ContainerModule.builder("home")
.addChildren(
        FunctionModule.builder("func", () -> 4),
        TextModule.builder("display-func", "func")
                .outputType(DISPLAY_APP_STATE)
);

app.setHome(home);
app.start();
```
Output:
```
4
Exiting...
```

If we don't need to return something to app state and just need to run some logic, we can provide a [`Runnable`](https://docs.oracle.com/javase/8/docs/api/java/lang/Runnable.html) instead. This is converted to a `Supplier` that returns `null` under the hood.

Let's try building an application that sets the text of a `TextModule` via a `FunctionModule`, then displays that text:
```java
ApplicationModule app = ApplicationModule.builder("app").build();

TextModule.Builder txt = TextModule.builder("txt", "old text");

ContainerModule.Builder home = ContainerModule.builder("home")
.addChildren(
        txt,
        FunctionModule.builder("func", () -> {
            txt.text("updated text!");
        }),
        txt
);

app.setHome(home);
app.start();
```
(Unexpected) Output:
```
old text
old text
Exiting...
```

Strangely, even though we update `txt` before its second appearance executes, the updated text never appears! The reason is a quirk of the execution schedule: after running a parent module, the application builds all its direct children before executing any of them. Since a built module's properties are immutable, changing the builder afterward doesn't affect modules that have already been built.

Notice that when we make the second appearance of `txt` a non-direct child, it works as expected:
```java
ApplicationModule app = ApplicationModule.builder("app").build();

TextModule.Builder txt = TextModule.builder("txt", "old text");

ContainerModule.Builder home = ContainerModule.builder("home")
.addChildren(
        txt,
        FunctionModule.builder("func", () -> {
            txt.text("updated text!");
        }),
        ContainerModule.builder("txt-wrapper")
                .addChild(txt)
);

app.setHome(home);
app.start();
```
Output:
```
old text
updated text!
Exiting...
```

This works, but it's a bit clunky and ad-hoc. A cleaner solution is to use the [`navigateTo`](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/TUIModule.html#navigateTo(com.calebleavell.jatui.modules.TUIModule.Builder)) method built into `TUIModule`:
```java
ApplicationModule app = ApplicationModule.builder("app").build();

TextModule.Builder txt = TextModule.builder("txt", "old text");

ContainerModule.Builder home = ContainerModule.builder("home")
.addChildren(
        txt,
        FunctionModule.builder("func", () -> {
            txt.text("updated text!");
            app.navigateTo(txt);
        })
);

app.setHome(home);
app.start();
```

This way, it's explicit that we're running `txt` based on some dynamic functionality.

We can also set the functionality of a `FunctionModule` via non-constructor methods. Since we just learned that a `FunctionModule` enables dynamic building, this can be useful. Also note that we are free to move the logic provided to the `FunctionModule` to their own methods.

Let's build a `FunctionModule` that returns the first day of 2026 until it's updated to return the current day:
```java
public static void main(String[] args) {

    ApplicationModule app = ApplicationModule.builder("app").build();

    FunctionModule.Builder getDate = FunctionModule.builder("date", DateHelper::getNewYears)
            .application(app); // set explicitly since getDate is outside the home tree

    ContainerModule.Builder home = ContainerModule.builder("home")
    .addChildren(
            FunctionModule.builder("update-date", () -> {
                getDate.function(DateHelper::getCurrDate);
                app.navigateTo(getDate);
            }),
            TextModule.builder("display-date", "date")
                    .outputType(DISPLAY_APP_STATE)
    );

    app.setHome(home);
    app.start();

}

public static class DateHelper {
    public static LocalDate getCurrDate() {
        return LocalDate.now();
    }

    public static LocalDate getNewYears() {
        return LocalDate.of(2026, 1, 1);
    }
}
```
Output (depends on when the program is run):
```
2026-10-21
Exiting...
```

We'll get more practice with dynamic building [later](https://github.com/Caleb-Leavell/Jatui/wiki/Worked-Example-3:-Rect-Toy).

<br>

## Worked Example
Let's incorporate all the primitive modules we've learned about into a real TUI. Let's stay on the same theme as the previous example and build a tool that gives the date n days after today. For example:
```
# of Days: 5
2026-10-26
```

First, let's define the core logic of the application:
```java
public class DaysAfter {
    public static void  main(String[] args) {

    }

    public static LocalDate nDaysFromNow(int n) {
        return LocalDate.now().plusDays(n);
    }
}
```

Next, let's define our basic TUI structure:
```java
public static void  main(String[] args) {
    ApplicationModule app = ApplicationModule.builder("app").build();

    ContainerModule.Builder home = ContainerModule.builder("home")
            .addChildren();

    app.setHome(home);
    app.start();
}
```

Next, let's define our input. We want to collect the number of days from the user, as well as convert it to an integer:
```java
TextInputModule.builder("get-n-days", "# Of Days: ")
        .addSafeHandler("n-days", Integer::parseInt)
```

Next, let's take that input and actually calculate the date. Note that in practice we'd probably want to make this an additional handler of the input to get the automatic handling, but since `parseInt` guarantees a non-null value, using a `FunctionModule` is sufficient for the purposes of this tutorial:
```java
 FunctionModule.builder("n-days-from-now", () -> {
    int nDays = app.getInput("n-days", Integer.class);
    return nDaysFromNow(nDays);
})
```

Next, let's display that output:
```java
TextModule.builder("display-output", "n-days-from-now")
        .outputType(TextModule.OutputType.DISPLAY_APP_STATE)
```

Finally, let's put everything together! For fun, we'll also make the input and output text blue:
```java
public class DaysAfter {
    public static void  main(String[] args) {
        ApplicationModule app = ApplicationModule.builder("app")
                .build();
    
        ContainerModule.Builder home = ContainerModule.builder("home")
                .addChildren(
                    TextInputModule.builder("get-n-days", "# Of Days: ")
                            .addSafeHandler("n-days", Integer::parseInt),
                    FunctionModule.builder("n-days-from-now", () -> {
                        int nDays = app.getInput("n-days", Integer.class);
                        return nDaysFromNow(nDays);
                    }),
                    TextModule.builder("display-output", "n-days-from-now")
                            .outputType(TextModule.OutputType.DISPLAY_APP_STATE)
                )
                .style(ansi().fgBlue());
    
        app.setHome(home);
        app.start();
    }

    public static LocalDate nDaysFromNow(int n) {
        return LocalDate.now().plusDays(n);
    }
}
```
Output (depends on when the program is run):

<img width="347" height="227" alt="image" src="https://github.com/user-attachments/assets/210e6c18-95be-49d7-a8b1-fc602971ecb9" />

<br>
<br>

Note that the error message displayed by a safe handler does not have styling by default. To achieve styling in the error message, custom error handling is required.

Congratulations! You now have a working understanding of how to put together all the module primitives to make TUIs. Next, we'll look at how to turn those primitives into resusable patterns!

*Next:* [Templates](https://github.com/Caleb-Leavell/Jatui/wiki/Templates)