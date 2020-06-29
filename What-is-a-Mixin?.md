# What is the Java Virtual Machine?
The Java Virtual Machine is layer of abstraction that allows the same program to run on all different kinds of machines independent of the actual hardware. Java programs are compile to java bytecode, which look a little bit different:

Take for instance the following method written in Java:
```
    private void dimensionChanged(ServerWorld targetWorld) {
        RegistryKey<World> registryKey = targetWorld.getRegistryKey();
        RegistryKey<World> registryKey2 = this.world.getRegistryKey();
        Criteria.CHANGED_DIMENSION.trigger(this, registryKey, registryKey2);
        if (registryKey == World.NETHER && registryKey2 == World.OVERWORLD && this.enteredNetherPos != null) {
            Criteria.NETHER_TRAVEL.trigger(this, this.enteredNetherPos);
        }

        if (registryKey2 != World.NETHER) {
            this.enteredNetherPos = null;
        }
    }
```

This method is then transformed into the following Java bytecode:
```
// access flags 0x2
  private dimensionChanged(Lnet/minecraft/server/world/ServerWorld;)V
   L0
    LINENUMBER 706 L0
    ALOAD 1
    INVOKEVIRTUAL net/minecraft/server/world/ServerWorld.getRegistryKey ()Lnet/minecraft/util/registry/RegistryKey;
    ASTORE 2
   L1
    LINENUMBER 707 L1
    ALOAD 0
    GETFIELD net/minecraft/server/network/ServerPlayerEntity.world : Lnet/minecraft/world/World;
    INVOKEVIRTUAL net/minecraft/world/World.getRegistryKey ()Lnet/minecraft/util/registry/RegistryKey;
    ASTORE 3
   L2
    LINENUMBER 708 L2
    GETSTATIC net/minecraft/advancement/criterion/Criteria.CHANGED_DIMENSION : Lnet/minecraft/advancement/criterion/ChangedDimensionCriterion;
    ALOAD 0
    ALOAD 2
    ALOAD 3
    INVOKEVIRTUAL net/minecraft/advancement/criterion/ChangedDimensionCriterion.trigger (Lnet/minecraft/server/network/ServerPlayerEntity;Lnet/minecraft/util/registry/RegistryKey;Lnet/minecraft/util/registry/RegistryKey;)V
   L3
    LINENUMBER 709 L3
    ALOAD 2
    GETSTATIC net/minecraft/world/World.NETHER : Lnet/minecraft/util/registry/RegistryKey;
    IF_ACMPNE L4
    ALOAD 3
    GETSTATIC net/minecraft/world/World.OVERWORLD : Lnet/minecraft/util/registry/RegistryKey;
    IF_ACMPNE L4
    ALOAD 0
    GETFIELD net/minecraft/server/network/ServerPlayerEntity.enteredNetherPos : Lnet/minecraft/util/math/Vec3d;
    IFNULL L4
   L5
    LINENUMBER 710 L5
    GETSTATIC net/minecraft/advancement/criterion/Criteria.NETHER_TRAVEL : Lnet/minecraft/advancement/criterion/NetherTravelCriterion;
    ALOAD 0
    ALOAD 0
    GETFIELD net/minecraft/server/network/ServerPlayerEntity.enteredNetherPos : Lnet/minecraft/util/math/Vec3d;
    INVOKEVIRTUAL net/minecraft/advancement/criterion/NetherTravelCriterion.trigger (Lnet/minecraft/server/network/ServerPlayerEntity;Lnet/minecraft/util/math/Vec3d;)V
   L4
    LINENUMBER 713 L4
   FRAME FULL [net/minecraft/server/network/ServerPlayerEntity T T net/minecraft/util/registry/RegistryKey] []
    ALOAD 3
    GETSTATIC net/minecraft/world/World.NETHER : Lnet/minecraft/util/registry/RegistryKey;
    IF_ACMPEQ L6
   L7
    LINENUMBER 714 L7
    ALOAD 0
    ACONST_NULL
    PUTFIELD net/minecraft/server/network/ServerPlayerEntity.enteredNetherPos : Lnet/minecraft/util/math/Vec3d;
   L6
    LINENUMBER 717 L6
   FRAME FULL [] []
    RETURN
   L8
    LOCALVARIABLE this Lnet/minecraft/server/network/ServerPlayerEntity; L0 L8 0
    LOCALVARIABLE targetWorld Lnet/minecraft/server/world/ServerWorld; L0 L8 1
    LOCALVARIABLE registryKey Lnet/minecraft/util/registry/RegistryKey; L1 L8 2
    // signature Lnet/minecraft/util/registry/RegistryKey<Lnet/minecraft/world/World;>;
    // declaration: registryKey extends net.minecraft.util.registry.RegistryKey<net.minecraft.world.World>
    LOCALVARIABLE registryKey2 Lnet/minecraft/util/registry/RegistryKey; L2 L8 3
    // signature Lnet/minecraft/util/registry/RegistryKey<Lnet/minecraft/world/World;>;
    // declaration: registryKey2 extends net.minecraft.util.registry.RegistryKey<net.minecraft.world.World>
    MAXSTACK = 4
    MAXLOCALS = 4
```

Mixins work on this level, modifying the Minecraft bytecode to do our bidding. This does have some limitations, but is still a powerful tool that allows us to modify the games behavior in a way that maintains compatibility with other mods.