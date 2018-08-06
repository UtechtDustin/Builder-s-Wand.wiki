The Builders-Wand currently has only one function in the API to add handlers to control if a Player is allowed to use the Wand.

First add the BuildersWand as dependency in your plugin.yml
```
depend: [BuildersWand]
```
After that you can add on any time your custom function, as example we want to disable the Wand while a player is not sprinting.

```
        BuildersWandApi.addcanBuildHandler(new canBuildHandler() {
            @Override
            public boolean canBuild(Player player, Location location) {
                return player.isSprinting();
            }
        });
```
Also its possible by Lambda
```
BuildersWandApi.addcanBuildHandler((player, location) -> player.isSprinting());
```

The first parameter is the player which use the Wand.   
The second parameter is the Block where the particle will be displayed and the Wand will stack the Blocks.