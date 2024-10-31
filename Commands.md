# ZithiumCommand Library Wiki

Welcome to the `ZithiumCommand` library wiki! This library simplifies creating and managing custom commands, including subcommands, in Bukkit/Spigot plugins.

## Table of Contents
1. [Installation](#installation)
2. [Creating Commands](#creating-commands)
3. [Registering Commands](#registering-commands)
4. [Adding Subcommands](#adding-subcommands)
5. [Tab Completion](#tab-completion)
6. [Full Example](#full-example)
7. [Troubleshooting](#troubleshooting)

---

## Installation

To integrate the `ZithiumCommand` library into your Bukkit/Spigot plugin:

1. **Clone or Download**: Clone this repository or download the source code.
2. **Import**: Add the `net.zithium.library.command` package to your plugin’s source code.
3. **Dependencies**: Ensure your project includes `Bukkit` or `Spigot` API as a dependency.

---

## Creating Commands

Each command is a class that extends `ZithiumCommand`. In your command class, implement the `defaultCommand` method to define what happens when the command is executed.

### Basic Command Example

```java
public class MyCommand extends ZithiumCommand {
    public MyCommand() {
        super("mycommand"); // Set the base command name
        setAliases(List.of("mycmd", "cmd")); // Optional: Set aliases
    }

    @Override
    public boolean defaultCommand(CommandSender sender, String label, String[] args) {
        sender.sendMessage("You ran the base command!");
        return true;
    }
}
```
---

## Registering Commands

Use the `registerCommand` method to register your custom command with the server’s command map.

### Registering a Command

In your plugin’s `onEnable` method, instantiate your command and call `registerCommand()`:

```java
@Override
public void onEnable() {
    MyCommand myCommand = new MyCommand();
    myCommand.registerCommand();
}

---

## Tab Completion

The `ZithiumCommand` library supports tab completion for subcommands. When users type `/mycommand`, the library suggests matching subcommands or aliases.

To further customize suggestions, override `onTabComplete` in your subcommand classes:

```java
@Override
public List<String> onTabComplete(CommandSender sender, Command command, String alias, String[] args) {
    List<String> suggestions = new ArrayList<>();
    // Add custom suggestions based on args
    return suggestions;
}
