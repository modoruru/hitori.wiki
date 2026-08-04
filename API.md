# Basic API

## Bukkit listeners
Listeners for modules are registered in the `Module#enable(EnableContext)` method:

```java
@Override
public void enable(EnableContext context) {
    context.listeners().register(
            new ExampleListener()
    );
}
```

## Commands
Commands for modules work through the [PaperMC's Command API](https://docs.papermc.io/paper/dev/command-api/basics/introduction/) and are also registered in the `Module#enable(EnableContext)` method. An example of good registration process:

```java
package docs.example;

import com.mojang.brigadier.arguments.IntegerArgumentType;
import com.mojang.brigadier.tree.LiteralCommandNode;
import io.papermc.paper.command.brigadier.CommandSourceStack;
import io.papermc.paper.command.brigadier.Commands;
import net.kyori.adventure.text.Component;
import org.bukkit.entity.Player;

public final class ExampleCommand {

    private ExampleCommand() {}

    public static LiteralCommandNode<CommandSourceStack> bootstrap() {
        return Commands.literal("example") // Name of the command
                .requires(source -> source.getSender() instanceof Player) // Requires sender of the command to be a player
                .then(Commands.argument("maximum", IntegerArgumentType.integer(1)) // Adds an integer argument to the command
                        .executes(context -> { // Executes only when argument is passed
                            int maximum = context.getArgument("maximum", int.class);

                            int randomValue = (int) (Math.random() * maximum);
                            context.getSource().getSender().sendMessage(Component.text(String.format(
                                    "Random value from 0 to %s: %s",
                                    maximum,
                                    randomValue
                            )));
                            return 1;
                        }))
                .build();
    }

}
```

```java
@Override
public void enable(EnableContext context) {
    context.commands().register(
            ExampleCommand.bootstrap()
    );
}
```

# Compatibility between modules

1. **Hard dependency**: Module A depends on module B. If module B is not present, module A will not start. Module A will only enable after module B is enabled. However, accessing module B classes inside module A's enable method is **not safe**.
2. **Optional dependency**: Module A can work without module B, but when B is present, module A wants to execute additional logic. In this case, module A can register an `enable hook` — logic that will execute once module B is enabled.
3. **Handling enable hooks**: Module B can handle other modules' enable hooks using `CompletableFuture` present in `EnableContext` by the name `enableHooksFuture`. This future is completed once all enable hooks from other modules has finished executing. It is also completed when no enable hooks is present.

## Declaring module dependency
```java
@Override
public void setupCompatibility(CompatibilityLayer compatibilityLayer) {
    compatibilityLayer.require(Key.key("hitori", "resourcepack"));
}
```
## Creating enable hook
```java
@Override
public void setupCompatibility(CompatibilityLayer compatibilityLayer) {
    Key resourcepackModuleKey = Key.key("hitori", "resourcepack");

    compatibilityLayer.addEnableHook(resourcepackModuleKey, () -> {
        PackModule packModule = Hitori.instance().moduleRepository()
                .<PackModule>getUnsafe(resourcepackModuleKey)
                .orElse(null);
        if(packModule == null);

        // use API of resourcepack module...
    });
}
```
## Handling enable hooks
```java
@Override
public void enable(EnableContext context) {
    context.enableHooksFuture().thenAccept(_ -> {
        // Executed when all enable hooks for this module has finished executing
    });
}
```