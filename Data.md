**Storage and Transfer rate are per-block value**   
**"~Wall" means the battery wall of that type**   
**"~" in Frame Block means it's the same as Wall Block**   
**>"xxx" means any filler block that's higher tier than "xxx"**   
**All mek value is mek's energy cube value / Configurable divider**   
|Battery Type|Frame Block|Wall Block                 |Filler Block              |Storage       |Transfer Rate |Explosion Resistance|
|------------|-----------|---------------------------|--------------------------|--------------|--------------|--------------------|
|Cobblestone |~          |Cobblestone (match tag)    |Air (No block)            |10000         |10            |FALSE               |
|Copper      |~          |~Wall                      |>Basic                    |80000         |80            |FALSE               |
|Iron        |~          |~Wall                      |>Basic                    |100000        |100           |FALSE               |
|Silver      |~          |~Wall                      |>Advanced                 |800000        |800           |FALSE               |
|Gold        |~          |~Wall                      |>Advanced                 |1000000       |1000          |FALSE               |
|Diamond     |~          |~Wall                      |Redstone Block            |10000000      |10000         |FALSE               |
|Obsidian    |~          |~Wall                      |Redstone Block            |10000000      |10000         |TRUE                |
|Menril      |~          |Block of Crystalized Menril|Redstone Block            |1000000       |1000          |FALSE               |
|Ultimate    |~          |~Wall                      |>Ultimate                 |MAX_LONG / 120|MAX_LONG / 120|TRUE                |
|Mek Basic   |Mek~Wall   |Air (No block)             |Basic Mek Core Material   |~             |~             |FALSE               |
|Mek Advanced|Mek~Wall   |Air (No block)             |Advanced Mek Core Material|~             |~             |FALSE               |
|Mek Elite   |Mek~Wall   |Air (No block)             |Elite Mek Core Material   |~             |~             |FALSE               |
|Mek Ultimate|Mek~Wall   |Air (No block)             |Ultimate Mek Core Material|~             |~             |FALSE               |  

**Because java's long limit, the Ultimate type have a max capacity (9223372036854775807), it won't be larger no matter how big the structure is! And if you use another mod to get the power amount in the structure, the limit is MAX_INT (2147483647). But the transfer rate (for only the ultimate type) is per-face instead of per-structure**