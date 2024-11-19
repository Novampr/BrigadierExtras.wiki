FabricMC example (Annotated System):
```java
// MyMod.java
public class MyMod implements ModInitializer {
    @Override
    public void onInitialize() {
        CommandRegistrationCallback.EVENT.register((commandDispatcher, commandBuildContext, commandSelection) -> {
            CommandBuilder.registerCommand(commandDispatcher, CommandSourceStack.class, new MyCommand());
        });
    }
}

// MyCommand.java
@Command("command")
public class MyCommand {
    @Path
    public Status noArgs(CommandSourceStack commandSourceStack) {
        commandSourceStack.sendSystemMessage(Component.literal("My command has been executed!"));
        return Status.SUCCESS;
    }

    @Path
    public Status addition(CommandSourceStack commandSourceStack, Integer integer1, Integer integer2) {
        commandSourceStack.sendSystemMessage(Component.literal("Addition output:"));
        commandSourceStack.sendSystemMessage(Component.literal(integer1 + " + " + integer2 + " = " + (integer1 + integer2)));
        return Status.SUCCESS;
    }

    @Path
    @Permission("my.command.subtraction")
    public Status subtraction(CommandSourceStack commandSourceStack, Literal subtract, Integer integer1, Integer integer2) {
        commandSourceStack.sendSystemMessage(Component.literal("Subtraction output:"));
        commandSourceStack.sendSystemMessage(Component.literal(integer1 + " - " + integer2 + " = " + (integer1 - integer2)));
        return Status.SUCCESS;
    }

    @OP
    @Path
    public Status op(CommandSourceStack commandSourceStack, Literal op) {
        commandSourceStack.sendSystemMessage(Component.literal("I'm OP, I'm all powerful!"));
        return Status.SUCCESS;
    }
}
```

PaperMC example (Annotated System):
```java
// MyPlugin.java
public class MyPlugin extends JavaPlugin {
    @Override
    public void onEnable() {
        PaperCommandUtils.register(this, new MyCommand());
    }
}

// MyCommand.java
@Command("command")
public class MyCommand {
    @Path
    public Status noArgs(CommandSourceStack commandSourceStack) {
        commandSourceStack.getSender().sendMessage(Component.text("My command has been executed!"));
        return Status.SUCCESS;
    }

    @Path
    public Status addition(CommandSourceStack commandSourceStack, Integer integer1, Integer integer2) {
        commandSourceStack.getSender().sendMessage(Component.text("Addition output:"));
        commandSourceStack.getSender().sendMessage(Component.text(integer1 + " + " + integer2 + " = " + (integer1 + integer2)));
        return Status.SUCCESS;
    }

    @Path
    @Permission("my.command.subtraction")
    public Status subtraction(CommandSourceStack commandSourceStack, Literal subtract, Integer integer1, Integer integer2) {
        commandSourceStack.getSender().sendMessage(Component.text("Subtraction output:"));
        commandSourceStack.getSender().sendMessage(Component.text(integer1 + " - " + integer2 + " = " + (integer1 - integer2)));
        return Status.SUCCESS;
    }

    @OP
    @Path
    public Status op(CommandSourceStack commandSourceStack, Literal op) {
        commandSourceStack.getSender().sendMessage(Component.text("I'm OP, I'm all powerful!"));
        return Status.SUCCESS;
    }
}
```