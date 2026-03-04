# Building from Primitives
We already have several [primitive modules](https://github.com/Caleb-Leavell/Jatui/wiki/Modules#the-primitive-modules) that allow us to build complex TUIs. But there are many common patterns that show up in TUI development (e.g., asking for confirmation, displaying a list, etc.). We want to be able to reuse what we've built in a way that is:
1. **Streamlined**, so when you know how to make one template, new ones become easier
2. **Abstract**, so we don't have to peer deeper than needed at the library internals
3. **Consistent**, so we have a clean contract that users of our template can rely on

## Abstraction Levels
Jatui supports 3 levels of abstracting complex modules that increase in both capability and complexity: Builder copying, Builder Methods, and Module Templates.

### Builder Copying
### Builder Methods
### Module Templates

## Built-in Templates

### ConfirmationPrompt
### NumberedList
### NumberedModuleSelector
### TextChain
### PasswordInput
### InputHandler
