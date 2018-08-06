The Builders-Wand currently has only one function in the Api to add Handlers to controll if a Player is allowed to use the Wand.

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