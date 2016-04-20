# MiniCmd User Guide
Welcome to the MiniCmd user guide. MiniCmd is a command framework for Bukkit that allows plugin developers to implmenent commands into their plugins dynamically, without having to register them in the `plugin.yml` file. The framework uses Bukkit's command preprocess events to handle command executions without having to use Bukkit internals.

## Download and install
If you have [Git](https://git-scm.com) and [Apache Maven](https://maven.apache.org) installed, downloading and installing MiniCmd is quite easy:
```
git clone https://github.com/TheLuca98/MiniCmd.git
cd MiniCmd
mvn
```
This will compile and install MiniCmd into your local Maven repository as well as generate the JavaDocs, which you'll be able to find in the subdirectory `target/site/apidocs`.

Alternatively, you can simply download the JAR from the [Releases](https://github.com/TheLuca98/MiniCmd/releases) page and import it in your IDE.

## Use
If you are using a Maven-based project, you need to declare MiniCmd in the `<dependencies>` section of your POM:
```xml
<dependency>
  <groupId>io.github.theluca98</groupId>
  <artifactId>MiniCmd</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency>
```
You also need to include MiniCmd into the JAR of your plugin. You can use the [Maven Shade Plugin](https://maven.apache.org/plugins/maven-shade-plugin/) to do so.

## Example
Here's an example of a class that handles a few commands:
```java
public class MyCommands {

    @Command("hello")
    public void hello(CommandSender sender, CommandArgs args) throws CommandException {
        sender.sendMessage(ChatColor.GOLD + "Hello world!");
    }

    @Command(value = "age", description = "Tells you what's your age.", usage = "<birth year>")
    public void age(Player sender, CommandArgs args) throws CommandException {
        int year = args.getInt(0), now = LocalDate.now().getYear();
        if (year >= now) {
            throw new CommandException("That's not possible!");
        }
        sender.sendMessage(ChatColor.AQUA + "You are " + (now - year) + " years old.");
    }

    @Command(value = "birthdate", usage = "<your age>")
    public void date(Player sender, CommandArgs args) throws CommandException {
        int age = args.getInt(0), now = LocalDate.now().getYear();
        if (age < 0) {
            throw new CommandException("That's not possible!");
        }
        sender.sendMessage(ChatColor.LIGHT_PURPLE + "You were born in " + (now - age) + ".");
    }

    @Command("testperms")
    @Permission("example.permission")
    public void perms(CommandSender sender, CommandArgs args) throws CommandException {
        sender.sendMessage(ChatColor.GREEN + "You have the required permission for this command!");
    }

}
```
To register those commands, you need to use `CommandManager`. Here's an example:
```java
public class MyPlugin extends JavaPlugin {

    private CommandManager manager;

    @Override
    public void onEnable() {
        manager = new CommandManager(this);
        manager.register(new MyCommands());
    }

    @Override
    public void onDisable() {
        manager = null;
    }

}
```

## Tips

* If you want a command to be executable only by players, have a `Player` as first parameter of the command method instead of a `CommandSender`. MiniCmd will take care of the rest.
* If you want a command method to require a specific permission to be executed, mark it with the `@Permission` annotation.
* A simple way to send an error message to the sender and block the execution of the command is to throw a `CommandException`. If you want the error message to be the command usage, just throw an `UsageException`.
* `CommandArgs` provides some nice methods, such as `getInt(index)` or `getPlayer(index)`. Check them out, they can be quite useful.
* You don't need to check if the user provided the required amount of arguments: MiniCmd does already take care of that.

## Missing features

* MiniCmd commands work for players and console, not for command blocks. This is intended. If you need your commands to work for command blocks, you must use Bukkit's native command API.
* MiniCmd commands won't appear in the `/help` list. This is intended. If you need that, you must use Bukkit's native command API.
* MiniCmd commands cannot be tab-completed. That feature will be added in a future release, since at the moment it's not possible due to a CraftBukkit/Spigot bug.