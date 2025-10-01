### LightningDeath versions changelogs

- Version 1.0.0:  
> Initial version  

- Version 1.0.1:  
> Changed commands syntax:  
> From:  
> /ld SetLightningCount <value (0,20)>  
> /ld SetIgnoreSelf <bool (true or false)>  
> To:  
> /ld LightningCount <0... 20>  
> /ld IncludePlayer <true, false)>  
  
> Changed code imports: reduces lines  
  
> Changed code for variable change (ignoreSelf > includePlayer)  
  
> Changed config file name (LightningDeath.json)

- Version 1.0.2:
> - Added support for 1.21.2, 1.21.3 & 1.21.4 with ModMenu '13.0.0-beta.1' and ClothConfigAPI '17.0.144'
> - Minor changes to README
> - Disclaimer: 1.21 & 1.21.1 are NOT compatible with this version due to a Minecraft code function change. In the next release, the compatibility in 'fabric.mod.json' will be updated to only support >= 1.21.2.

- Version 1.1.0:
> - Fixed / added more precision for lightning bolt spawning. Now bolts will spawn with decimal point precision
> - Removed the logging feature
> - Minor fixes to README, modified to match logging feature removal

- Version 2.0.0:
> - Removed all ModMenu support
> - Changed and re-made README
> - Added frame-precise lightning bolt spawning (before was only every tick)
> - Removed the ability to change lightning count -> now with commands you can toggle the whole mod or toggle the `IncludePlayer` option

- Version <=1.21.1 2.0.0:
> - Ported version 2.0.0 to 1.21 and 1.21.1; Only change is the `EntityType.LIGHTNING_BOLT.create()` method parameters

- Version 2.0.1:
> - Added stability by removing the possibility of having a `ConcurrentModificationException` under some scenarios
> - From now on versions will be released only for >=1.21.2

- Version 2.0.2:
> - Modified README
> - Added latest build versions
> - Fixed / added links in ModMenu page

- Version 2.1.0:
> - Modified README
> - Added latest build versions
> - Removed config and commands, now the mod has only the "main feature"
> - Now support for 1.20-1.20.4 and 1.21-1.21.8  
  
1.21.9:  
> - Added support for 1.21.9
> - Closed 1.21.2-1.21.8 range
> - Added latest build versions