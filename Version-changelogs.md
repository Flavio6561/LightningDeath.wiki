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