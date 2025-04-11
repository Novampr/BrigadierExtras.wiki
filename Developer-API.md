# Annotated Commands

One utility Brigadier Extra adds is annotated commands! Here is a quick bootstrap for each platform on how to register a command.

**FabricMC**
```java
// MyMod.java
public class MyMod implements ModInitializer {
    @Override
    public void onInitialize() {
        CommandRegistrationCallback.EVENT.register((commandDispatcher, commandBuildContext, commandSelection) -> {
            CommandBuilder.registerCommand(commandDispatcher, CommandSourceStack.class, new MyFabricCommand());
        });
    }
}
```

**PaperMC**
```java
// MyPlugin.java
public class MyPlugin extends JavaPlugin {
    @Override
    public void onEnable() {
        PaperCommandUtils.register(this, new MyPaperCommand());
    }
}
```

**Velocity**
```java
// MyPlugin.java
@Plugin(/* .. */)
public class MyPlugin {
    @Subscribe
    public void onProxyInitialization(ProxyInitializeEvent event) {
        VelocityCommandUtils.register(this, new MyVelocityCommand());
    }
}
```

The rest of this page assumes you are using FabricMC, but can be easily adapted to the platform you need due to the similarities.

To start a command, create a class and annotate it with `Command` like so

```java
package com.example.mod;

import net.nova.brigadierextras.annotated.Command;
import net.nova.brigadierextras.annotated.Path;

@Command("mycommand")
public class MyFabricCommand {

}
```

You'll see `Path` was also imported, this is required to create well, a path of the command

```java
package com.example.mod;

import net.minecraft.commands.CommandSourceStack;
import net.minecraft.network.chat.Component;
import net.nova.brigadierextras.Status;
import net.nova.brigadierextras.annotated.Command;
import net.nova.brigadierextras.annotated.Path;

@Command("mycommand")
public class MyFabricCommand {
    @Path
    public Status handle(CommandSourceStack commandSourceStack) {
        commandSourceStack.sendSystemMessage(Component.literal("mycommand has been executed!"));
        return Status.SUCCESS;
    }
}
```

As you can see, we must return a `Status` (or optionally, an int or void), we must annotate a path with `Path` and the first parameter must be `CommandSourceStack` (or your custom sender)

## Arguments

Next, we can add some arguments, this is quite simple too.

```java
package com.example.mod;

import net.minecraft.commands.CommandSourceStack;
import net.minecraft.network.chat.Component;
import net.nova.brigadierextras.Status;
import net.nova.brigadierextras.annotated.Command;
import net.nova.brigadierextras.annotated.Path;

@Command("mycommand")
public class MyFabricCommand {
    @Path
    public Status handle(CommandSourceStack commandSourceStack, Literal add, Integer number1, Integer number2) {
        commandSourceStack.sendSystemMessage(Component.literal( number1 + " + " + number2 + " = " + (number1 + number2) ));
        return Status.SUCCESS;
    }
}
```

As you can see, we added a `Literal`, the name of the parameter dictates what the literal needed to type in game will be.


> [!WARNING]  
> To see the right name instead of `arg1`, `arg2` etc. You must add a line to your buildscript to ensure parameter names are compiled.
> 
> **Gradle**:
> ```groovy
> compileJava {
>     options.compilerArgs << '-parameters'
> }
> ```
>
> **Maven**: (You may merge this with your existing configurations if needed)
> ```xml
> <build>
>     <plugins>
>         <plugin>
>             <groupId>org.apache.maven.plugins</groupId>
>             <artifactId>maven-compiler-plugin</artifactId>
>             <version>LATEST VERSION HERE</version> <!-- Edit this version to the latest -->
>             <configuration>
>                 <compilerArgs>
>                     <arg>-parameters</arg>
>                 </compilerArgs>
>             </configuration>
>         </plugin>
>     </plugins>
> </build>
> ```

Now, running this command in game should give you a working result.

> Example: /mycommand add 1 2
>
> Output: 3

## Custom Senders (0.3.x >=)

Registering a custom sender is a fairly easy job to do.

You want to implement the `SenderConversion` interface, this requires you define the dispatcher class, the custom sender class and converting from the dispatcher class to the custom sender class.

The dispatcher class is referred to as the source class while the custom sender class is referred to the result class.

You register the `SenderConversion` using the following method:

```java
CommandBuilder.registerSenderConversion(new MySenderConversion());
```

Once you've done this, you can then register your commands using your custom senders instead.

## Custom Senders (0.1.x - 0.2.x)

To register a custom sender in Fabric you need to change how you register the command a little bit:

```java
CommandRegistrationCallback.EVENT.register((commandDispatcher, commandBuildContext, commandSelection) -> {
    CommandBuilder.registerCommand(commandDispatcher, FabricCommandSender.class, CommandSourceStack.class, FabricCommandSender::new, new MyFabricCommand());
});
```

> [!NOTE]  
> To do this in PaperMC you must do the following:
> ```java
> PaperCommandUtils.register(this, PaperCommandSender.class, PaperCommandSender::new, new MyPaperCommand()); // `this` refers to your `JavaPlugin` instance
> ```
>
> To do this in Velocity you must do the following:
> ```java
> VelocityCommandUtils.register(VelocityCommandSender.class, VelocityCommandSender::new, new CommandAndData(commandMeta, new MyVelocityCommand())); // `this` refers to your `JavaPlugin` instance
> ```

To break it down, the method requires the following:
- The dispatcher to register to
- The customer sender class you wish to use (May be an interface)
- The sender class of the dispatcher
- A lambda creating your custom sender class from the sender class of the dispatcher
- An instance of your command

The code of `FabricCommandSender` can be seen here:
```java
package com.example.mod;

import net.minecraft.commands.CommandSourceStack;
import net.minecraft.network.chat.Component;

public class FabricCommandSender {
    private final CommandSourceStack commandSourceStack;

    public FabricCommandSender(CommandSourceStack commandSourceStack) {
        this.commandSourceStack = commandSourceStack;
    }

    public void sendMessage(Component component) {
        commandSourceStack.sendSystemMessage(component);
    }
}
```

Now, instead of your first parameter being `CommandSourceStack`, you can use `FabricCommandSender`!

```java
package com.example.mod;

import net.minecraft.network.chat.Component;
import net.nova.brigadierextras.Status;
import net.nova.brigadierextras.annotated.Command;
import net.nova.brigadierextras.annotated.Path;

@Command("mycommand")
public class MyFabricCommand {
    @Path
    public Status handle(FabricCommandSender commandSender, Literal add, Integer number1, Integer number2) {
        commandSender.sendMessage(Component.literal( number1 + " + " + number2 + " = " + (number1 + number2) ));
        return Status.SUCCESS;
    }
}
```

Custom senders are very useful when making a command for multiple platforms, as the sender can be an interface and you can implement the interface on each platform.