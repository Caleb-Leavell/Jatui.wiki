# Building from Primitives
We already have several [primitive modules](https://github.com/Caleb-Leavell/Jatui/wiki/Modules#the-primitive-modules) that allow us to build complex TUIs. But there are many common patterns that show up in TUI development (e.g., asking for confirmation, displaying a list, etc.). We want to be able to reuse what we've built in a way that is:
1. **Streamlined**, so when you know how to make one template, new ones become easier
2. **Abstract**, so we don't have to peer deeper than needed at the library internals
3. **Consistent**, so we have a clean contract that users of our template can rely on

## Abstraction Levels
Jatui supports 3 levels of abstracting complex modules that increase in both capability and complexity: Builder copying, Builder Methods, and Module Templates.

### Builder Copying
Builder Copying is the most straightforward way to abstract modules. To use this pattern, we simply define a module like normal with the properties we want to re-use.

Example:

Let's define a module that defines the styling for bold, gold-colored text.
```java
TextModule.Builder goldText = TextModule.builder("text-template", "[placeholder]")
        .style(ansi().bold().fgRgb(255, 200, 0));
```
Next, let's instantiate it by using the [`getCopy`](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/TUIModule.Builder.html#getCopy())  method:
```java
TextModule.Builder instantiated1 = goldText.getCopy()
        .text("First Instance");
```
Output:

<img width="292" height="50" alt="image" src="https://github.com/user-attachments/assets/486b20c4-d390-4381-aee4-97b26d67010e" />

We can also make adjustments to the copied module. 

The [`getCopy`](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/TUIModule.Builder.html#getCopy()) method allows us to get a fresh instance of the abstracted builder so that we can make changes to it as needed without affecting the template. Let's add a gray background:
```java
TextModule.Builder instantiated2 = goldText.getCopy()
        .text("Second Instance")
        .appendStyle(ansi().bgRgb(100, 100, 100));

instantiated2.build().start();
```
Output:

<img width="262" height="60" alt="image" src="https://github.com/user-attachments/assets/d2c143ce-112d-4e4c-9316-b11095d2381f" />

[`getCopy`](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/TUIModule.Builder.html#getCopy()) is a full deep copy, so it also includes children! 

[example]

### Builder Methods
### Module Templates

## Built-in Templates

### ConfirmationPrompt
### NumberedList
### NumberedModuleSelector
### TextChain
### PasswordInput
### InputHandler
