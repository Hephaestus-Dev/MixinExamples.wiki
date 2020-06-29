# What is the Java Virtual Machine?
The Java Virtual Machine is layer of abstraction that allows the same program to run on all different kinds of machines independent of the actual hardware. Java programs are compile to java bytecode, which look a little bit different:

Take for instance the following method written in Java:
```
    private void updateScores(ScoreboardCriterion criterion, int score) {
        this.getScoreboard().forEachScore(criterion, this.getEntityName(), (scoreboardPlayerScore) -> {
            scoreboardPlayerScore.setScore(score);
        });
    }
```

This method is then transformed into the following Java bytecode:
```
  // access flags 0x2
  private updateScores(Lnet/minecraft/scoreboard/ScoreboardCriterion;I)V
   L0
    LINENUMBER 467 L0
    ALOAD 0
    INVOKEVIRTUAL net/minecraft/server/network/ServerPlayerEntity.getScoreboard ()Lnet/minecraft/scoreboard/Scoreboard;
    ALOAD 1
    ALOAD 0
    INVOKEVIRTUAL net/minecraft/server/network/ServerPlayerEntity.getEntityName ()Ljava/lang/String;
    ILOAD 2
    INVOKEDYNAMIC accept(I)Ljava/util/function/Consumer; [
      // handle kind 0x6 : INVOKESTATIC
      java/lang/invoke/LambdaMetafactory.metafactory(Ljava/lang/invoke/MethodHandles$Lookup;Ljava/lang/String;Ljava/lang/invoke/MethodType;Ljava/lang/invoke/MethodType;Ljava/lang/invoke/MethodHandle;Ljava/lang/invoke/MethodType;)Ljava/lang/invoke/CallSite;
      // arguments:
      (Ljava/lang/Object;)V, 
      // handle kind 0x6 : INVOKESTATIC
      net/minecraft/server/network/ServerPlayerEntity.method_14250(ILnet/minecraft/scoreboard/ScoreboardPlayerScore;)V, 
      (Lnet/minecraft/scoreboard/ScoreboardPlayerScore;)V
    ]
    INVOKEVIRTUAL net/minecraft/scoreboard/Scoreboard.forEachScore (Lnet/minecraft/scoreboard/ScoreboardCriterion;Ljava/lang/String;Ljava/util/function/Consumer;)V
   L1
    LINENUMBER 470 L1
    RETURN
   L2
    LOCALVARIABLE this Lnet/minecraft/server/network/ServerPlayerEntity; L0 L2 0
    LOCALVARIABLE criterion Lnet/minecraft/scoreboard/ScoreboardCriterion; L0 L2 1
    LOCALVARIABLE score I L0 L2 2
    MAXSTACK = 4
    MAXLOCALS = 3
```

Mixins work on this level, modifying the Minecraft bytecode to do our bidding. This does have some limitations, but is still a powerful tool that allows us to modify the games behavior in a way that maintains compatibility with other mods.