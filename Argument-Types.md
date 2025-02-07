This page is to simply list which argument Types have been implemented on which platforms.

# Base
- `java.lang.Integer`
- `java.lang.Long`
- `java.lang.Float`
- `java.lang.Double`
- `java.lang.Boolean`
- `java.lang.String`
- `net.nova.brigadierextras.annotated.GreedyString`
- `net.nova.brigadierextras.annotated.SingleWord`
- Any Enum (Uses the String Argument Type with suggestions)

# PaperMC (extends Base)
- `org.bukkit.block.BlockState`
- `org.bukkit.inventory.ItemStack`
- `io.papermc.paper.command.brigadier.argument.predicate.ItemStackPredicate`
- `net.kyori.adventure.text.format.NamedTextColor`
- `net.kyori.adventure.text.Component`
- `net.kyori.adventure.text.format.Style`
- `org.bukkit.scoreboard.DisplaySlot`
- `org.bukkit.NamespacedKey`
- `net.kyori.adventure.key.Key`
- `io.papermc.paper.command.brigadier.argument.range.IntegerRangeProvider`
- `io.papermc.paper.command.brigadier.argument.range.DoubleRangeProvider`
- `org.bukkit.World`
- `org.bukkit.GameMode`
- `org.bukkit.HeightMap`
- `java.util.UUID`
- `org.bukkit.scoreboard.Criteria`
- `io.papermc.paper.entity.LookAnchor`
- `net.nova.brigadierextras.paper.wrappers.Time`
- `org.bukkit.block.structure.Mirror`
- `org.bukkit.block.structure.StructureRotation`
- `com.destroystokyo.paper.profile.PlayerProfile[]`
- `io.papermc.paper.math.BlockPosition`
- `io.papermc.paper.math.FinePosition`
- `net.kyori.adventure.chat.SignedMessage`
- `org.bukkit.entity.Player`
- `org.bukkit.entity.Player[]`
- `org.bukkit.entity.Entity`
- `org.bukkit.entity.Entity[]`

# FabricMC (extends Base) [In Mojmaps]
- `net.minecraft.commands.arguments.AngleArgument.SingleAngle`
- `net.minecraft.ChatFormatting`
- `net.minecraft.network.chat.Component`
- `net.minecraft.nbt.CompoundTag`
- `net.nova.brigadierextras.fabric.wrappers.Dimension`
- `net.minecraft.commands.arguments.EntityAnchorArgument.Anchor`
- `net.minecraft.world.level.GameType`
- `net.minecraft.world.level.levelgen.Heightmap.Types`
- `net.minecraft.commands.arguments.MessageArgument.Message`
- `net.minecraft.commands.arguments.NbtPathArgument.NbtPath`
- `net.minecraft.nbt.Tag`
- `net.minecraft.world.scores.criteria.ObjectiveCriteria`
- `net.minecraft.commands.arguments.OperationArgument.Operation`
- `net.minecraft.core.particles.ParticleOptions`
- `net.minecraft.resources.ResourceLocation`
- `net.minecraft.world.scores.DisplaySlot`
- `net.nova.brigadierextras.fabric.wrappers.Slot`
- `net.minecraft.world.inventory.SlotRange`
- `net.minecraft.network.chat.Style`
- `net.minecraft.world.level.block.Mirror`
- `net.minecraft.world.level.block.Rotation`
- `java.util.UUID`
- `net.minecraft.commands.arguments.blocks.BlockPredicateArgument.Result`
- `net.minecraft.commands.arguments.blocks.BlockInput`
- `net.nova.brigadierextras.fabric.wrappers.Rotation` // Not an enum unlike the previous `Rotation`, this one has more control!!!
- `net.minecraft.commands.arguments.item.ItemInput`
- `net.minecraft.commands.arguments.item.ItemPredicateArgument.Result`
- `net.nova.brigadierextras.fabric.wrappers.Time`
- `net.minecraft.core.BlockPos`
- `net.minecraft.server.level.ColumnPos`
- `net.minecraft.world.phys.Vec2`
- `net.minecraft.world.phys.Vec3`
- `net.minecraft.world.scores.PlayerTeam`
- `net.minecraft.world.scores.Objective`
- `net.minecraft.world.scores.ScoreHolder`
- `net.minecraft.world.scores.ScoreHolder[]`
- `net.minecraft.server.level.ServerPlayer`
- `net.minecraft.server.level.ServerPlayer[]`
- `net.minecraft.world.entity.Entity`
- `net.minecraft.world.entity.Entity[]`
- `com.mojang.authlib.GameProfile[]`
- `net.minecraft.commands.functions.CommandFunction<CommandSourceStack>[]`

# Velocity (extends Base)
- `com.velocitypowered.api.proxy.Player`
- `com.velocitypowered.api.proxy.server.RegisteredServer`
