### Minimal requirements
[ ] - required <br>
( ) - optional <br>
Format: [Material] [Amount] (tags)<br>
For example in  yaml config:
```
itemList:
  - item: 'DIAMOND_SWORD 1'
```
### Usefull links
[MATERIAL LIST](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) <br>
[ENCHANTMENTS LIST](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html)<br>
[POTION LIST](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html)<br>
[ YAML PARSER](https://yaml-online-parser.appspot.com/)<br>

### Tags format<br>
Tag format: [tag]:"[value]"<br>
Tags being separated by spacebar<br>
For example in  yaml config:<br>
```
itemList:
  - item: 'DIAMOND_SWORD 1 name:"Custom Sword" lore:"This is first line \nThis is 2nd line \nThis is 3rd line"'
```
Make sure you put your item in ' ' brackets to avoid errors.<br>
You can parse your yaml file with online [ YAML PARSER](https://yaml-online-parser.appspot.com/) <br>

### Avaliable tags for now (with examples)
  - book:"protection:5,mending:1"<br>
  - enchants:"sharpness:5,mending:1"<br>
  - head:"MrDarkiMC"<br>
  - name:"Custom Display Name"<br>
  - lore:"This is first line \nThis is 2nd line \nThis is 3rd line"<br>
  - potion:"strength:2:3000,speed:2:3000" #potion:"[type]:[amplifier]:[duration]" # this applies to POTION and TIPPED_ARROW
