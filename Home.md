## Jatui Wiki

*Note: This wiki is still in progress.*

Welcome to Jatui! The goal of this wiki is to provide a beginner-friendly introduction to the most important features of this library. If you ever need a detailed overview of a specific feature, the javadoc is available [here](https://caleb-leavell.github.io/Jatui/). Instructions for getting set up can be found in the [README](https://github.com/Caleb-Leavell/Jatui#installation-and-getting-started).

## Table of Contents
- `*` = Done
- `~` = In-Progress
- `x` = Not Started

1. [Home](https://github.com/Caleb-Leavell/Jatui/wiki) `*`
2. [Modules](https://github.com/Caleb-Leavell/Jatui/wiki/Modules) `*`
3. [Templates](https://github.com/Caleb-Leavell/Jatui/wiki/Templates) `~`
4. [Builders and Properties](https://github.com/Caleb-Leavell/Jatui/wiki/Builders-and-Properties) `x`
5. [Input and Application State](https://github.com/Caleb-Leavell/Jatui/wiki/Input-and-Application-State) `x`
6. [App Navigation](https://github.com/Caleb-Leavell/Jatui/wiki/App-Navigation) `x`
7. [Testing](https://github.com/Caleb-Leavell/Jatui/wiki/Testing) `x`
8. [Worked Example: Random Number](https://github.com/Caleb-Leavell/Jatui/wiki/Worked-Example-1:-Random-Number) `x` (the code demos are complete though!)
9. [Worked Example: Install Wizard](https://github.com/Caleb-Leavell/Jatui/wiki/Worked-Example-2:-Install-Wizard) `x`
10. [Worked Example: Rect Toy](https://github.com/Caleb-Leavell/Jatui/wiki/Worked-Example-3:-Rect-Toy) `x`


## What is Jatui?

Jatui is a modular Java library for building cooked-terminal text user interfaces. 
It focuses on scalability, composability, and readability by structuring applications as reusable modules.

## Motivation

The Cooked-terminal Text User Interface is one of the most basic forms of UI, surpassed only by argument-parsing Command-Line Interfaces. For many applications (e.g., prototypes, tools, installers, experimentation), a cooked-terminal TUI is the best choice because it's straightforward to implement and is supported by more platforms. However, writing a TUI in native Java can get very messy very quickly. To demonstrate this, let's build a simple random number generator:

```java
        Scanner scanner = new Scanner(System.in);

        while(true) {
            System.out.print("Maximum Number (or -1 to exit): ");
            int max;
            try {
                max = Integer.parseInt(scanner.nextLine());
            }
            catch(NumberFormatException e) {
                System.out.println("Invalid Number");
                continue;
            }

            if (max < 0) {
                System.out.print("Exit (y/n)? ");
                if (scanner.nextLine().equalsIgnoreCase("y")) break;
                else continue;
            }

            int n = getRandomInt(max);
            System.out.println("Generated Number: " + n);
        }

        System.out.println("Exiting...");
```

This example is fairly straightforward to follow, but suppose you implemented this then decided you needed to make a refactor to the application (e.g., adding ansi styling, changing the input source, reusing a piece of the TUI with some tweaks, etc.). This would all be doable, but it becomes very painful to implement and readability goes downhill very quickly the bigger the project gets. In short, **native Java becomes more difficult to scale and maintain** the more complex an application grows.

This is how you would implement the same application using Jatui:

```java
ApplicationModule app = ApplicationModule.builder("app").build();

        ConfirmationPrompt confirmExit = ConfirmationPrompt.builder("confirm-exit",
                        "Exit (y/n)? ") // also accepts yes/no as valid inputs by default
                .application(app)
                .addOnConfirm(app::terminate)
                .addOnDeny(app::restart);

        ContainerModule.Builder home = ContainerModule.builder("home")
                .addChildren(
                        TextInputModule.builder("max-input", "Maximum Number (or -1 to exit): ")
                                .addSafeHandler("random-number", input -> {
                                    int max = Integer.parseInt(input); // automatically reruns on RuntimeException
                                    if(max < 0) {
                                        app.navigateTo(confirmExit);
                                        return -1;
                                    }

                                    return getRandomInt(max);
                                }),
                        TextChain.builder("display-module-output")
                                .addText("Generated Number: ")
                                .addModuleOutput("random-number").newLine(),
                        ModuleFactory.restart("restart-app", app)
                );

        app.setHome(home);
        app.start();
```

You can quickly see that almost everything in this library is designed to make your applications as easy as possible to scale, reuse, and adjust as needed. For example, if you decided you wanted everything in your application to be blue except your confirmation, you would simply add:
```java
.style(ansi().fg(Ansi.Color.BLUE)) // ansi() provided by Jansi
```
to the end of the home module. 

The purpose of this example is to show that, while native Java remains useful for simple cases, Jatui is often the superior choice when complexity starts creeping into your TUI. This wiki will walk through the core concepts of Jatui and demonstrate how to build scalable, modular TUIs using the library.

*Next:* [A Modular Approach to TUIs ](https://github.com/Caleb-Leavell/Jatui/wiki/Modules)