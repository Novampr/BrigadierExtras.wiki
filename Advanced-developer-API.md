Perhaps the regular inputs aren't enough for your annotated commands? This is where you can add your own!

# Arguments

You can register a class and an `ArgumentType` to define something you can use in your annotated commands. We'll take a simple argument already added in the Fabric version of BrigadierExtras as our example here.

```java
CommandBuilder.registerArgument(UUID.class, UuidArgument.uuid());
```

This means when defining a parameter, we can now use UUID without any issues in our command, it will use that `ArgumentType` when building the command.

## Wrappers

What if we have 2 argument types returning the same thing however? We can't do this for time:

```java
CommandBuilder.registerArgument(Integer.class, TimeArgument.time());
```

That will produce an error since `Integer` is already registered internally. So how can we get around this? You can use a wrapper class!

```java
CommandBuilder.registerArgument(Time.class, TimeArgument.time(), Time::new);
```

Here you can see that we use `Time` as our class to register, but of course, the `TimeArgument` doesn't know what `Time` is, it only produces an `Integer`, so this is where the last parameter comes in which is a lambda which takes in the `Integer` from time (this changes depending on the `ArgumentType`) and creates a `Time` instance. The code for `Time` can be seen here:

```java
public record Time(Integer time) {}
```

As you can see, it's a simple record which holds an `Integer`, you can get the `Integer` simply by `Time#time()`

# Resolvers

Maybe you have a command which returns an object with some data but you can't use it until you have access to your command sender? You could resolve it in your command, or you could use a resolver! For example, we'll use `BlockPos` in Fabric.

To do this with wrappers you *could* do this:

```java
// MyFabricMod.java
CommandBuilder.registerArgument(BlockPosWrapper.class, BlockPosArgument.blockPos(), BlockPosWrapper::new);

// BlockPosWrapper.java
public record BlockPosWrapper(Coordinates value) {}

// MyFabricCommand.java
@Path
public Status handle(CommandSourceStack sender, BlockPosWrapper blockPosWrapper) {
    BlockPos blockPos = blockPosWrapper.value().getBlockPos(sender);

    /* ... */

    return Status.SUCCESS;
}
```

But that's very clunky and bloated, it doesn't really need to be.

Instead we can do this!

```java
// MyFabricMod.java
CommandBuilder.registerResolver(new BlockPosResolver());

// BlockPosResolver.java
public class BlockPosResolver implements Resolver<BlockPos, CommandSourceStack> {
    @Override
    public Class<CommandSourceStack> getExpectedSenderClass() {
        return CommandSourceStack.class;
    }

    @Override
    public Class<BlockPos> getArgumentClass() {
        return BlockPos.class;
    }

    @Override
    public RequiredArgumentBuilder<CommandSourceStack, ?> generateArgumentBuilder(String name) {
        return RequiredArgumentBuilder.argument(name, BlockPosArgument.blockPos());
    }

    @Override
    public BlockPos getType(CommandContext<CommandSourceStack> context, String name) {
        return BlockPosArgument.getBlockPos(context, name);
    }
}

// MyFabricCommand.java
@Path
public Status handle(CommandSourceStack sender, BlockPos blockPos) {
    /* ... */

    return Status.SUCCESS;
}
```

You may think well this is bigger no? Well, yes it is, but it does provide a better experience for developers when using these classes, BlockPos is done in a resolver manner to make it simpler to use.

# Modifiers

Maybe you want to modify a command based on a certain condition? Simple! You can use Root, Branch or Annotation modifiers.

## Root modifiers

Root modifiers will modify the literal node at the top of your command (so the one with your command name) in any way you see fit, an example may be to make your command OP only, you could check if it's your command and add a require if so.

```java
CommandBuilder.registerRootModifier(new RootModifier(0, (argumentBuilder, commandClass) -> {
    if (commandClass.equals(MyFabricCommand.class)) {
        argumentBuilder = argumentBuilder.requires(sender -> ((CommandSourceStack) sender).hasPermission(4));
    }
    
    return argumentBuilder;
}));
```

This simply checks if it is your command, adds the requires part of the method and then returns it, if it isn't yours, it will just return the `argumentBuilder` unmodified.

## Branch modifiers

This is very similar to root modifiers, so won't have so much of a guide, it's a very similar concept, but gives you a `Method` instance too, this modifiers per `Path`

```java
CommandBuilder.registerBuilderModifier(new BranchModifier(0, (argumentBuilder, method, clazz) -> {
    if (clazz.equals(MyFabricCommand.class)) {
        argumentBuilder = argumentBuilder.requires(sender -> ((CommandSourceStack) sender).hasPermission(4));
    }
    return argumentBuilder;
}));
```

This would do the same as the previous example, but is here to show syntax.

## Annotation modifiers

This is a bit different from the other 2, but is still a very similar concept. You create the `AnnotationModifer` with a priority, annotation class and what to do if the annotation is present.

```java
// This is what powers the OP annotation in the Fabric Brigadier Extras
CommandBuilder.registerAnnotationModifier(
        new AnnotationModifier<>(
                0,
                OP.class,
                (argumentBuilder, op) -> {
                    int opValue;
                    try {
                        if (minecraftServer instanceof DedicatedServer dedicatedServer) {
                            opValue = dedicatedServer.getProperties().opPermissionLevel;
                        } else {
                            opValue = 4;
                        }
                    } catch (Exception e) { // Honestly not sure what happens on the Integrated Server if I referance Dedi, lets not find out
                        opValue = 4;
                    }
                    int finalOpValue = opValue;
                    return argumentBuilder.requires(
                            sender -> ((CommandSourceStack) sender).hasPermission(op.value() < 0 ? finalOpValue : op.value())
                    );
                }
        )
);
```

If `OP` is present on the class, this will modify the top literal of your command, else if it's on a path, it will modify that specific branch, it gives access to `OP` so you can grab values from there, in this case it's the OP value. If it's below 0 then it will use the default from the server.