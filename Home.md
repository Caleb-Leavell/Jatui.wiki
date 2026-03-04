# Jatui Wiki (**Work In Progress**)

Welcome to Jatui! The goal of this wiki is to provide a beginner-friendly introduction to the most important features of this library. If you ever need a detailed overview of a specific feature, the javadoc is available [here](https://caleb-leavell.github.io/Jatui/).

## Motivation
The Cooked-terminal Text User Interface is one of the most basic forms of UI (trumped only by arg-parsing CLIs). 

## A Modular Approach to TUIs
At the core of Jatui is the [TUIModule](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/TUIModule.html). Every TUIModule has the following immutable properties:
- `name` (the identifier of the module; should be unique!)
- `application` (the [ApplicationModule](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/modules/ApplicationModule.html) orchestrating the TUI).
- `scanner` (to read input from)
- `printStream` (to write output to)
- `ansi` (to determine the styling of the module)
- `enableAnsi` (a flag that says whether the styling should be applied)

Additionally, every TUIModule has a list of `children` modules that will be linearly run after the parent finishes execution. This fundamentally makes a Jatui TUI a [Directed Graph](https://caleb-leavell.github.io/Jatui/com/calebleavell/jatui/core/DirectedGraphNode.html) of modules. 

Every TUIModule has the ability to be run. 

## The Primitive Modules