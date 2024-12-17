This allows you to create message with <br>
1)enable/disable function<br>
2)PlaceholdersAPI parsing<br>
3)Hex color parsing<br>
4)Local placeholders parsing

This one takes string list from Configs.Defaults.mainConfig <br>
Use<br> 
```
public static Configs config;

   onEnable(){
   SatanicLib.setupLib(this); //this - class extends JavaPugin 
   config = Configs.Defaults.setupConfig()
   }
```
 <br>to setup your config so it will work<br>
Player can be null(only for broadcast, ops, and getText method)<br>
Usage example:<br>
new KeyedMessage(player,"messages.reach-maximum-homes,Map.of("{homesCount}",homes.getHomes())")<br>

Configuration example
```
messages:
  reach-maximum-homes:
    enable: true
    text:
      - 'This is fancy text parsed with PAPI & hex support'
      - '&7 Dear %player_name%, your homes count: {homesCount}'
```
Text also can be an String, just use 1 line of list