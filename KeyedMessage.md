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
```
new KeyedMessage(player,"messages.bought-success",Map.of("\\{amount}",String.valueOf(sellAmount),"\\{price}",String.valueOf(totalmoney))).send();
```
Make sure you put \\\ to your brackets. otherwise method will throw Illigal repetition exeption<br>

Configuration example
```
messages:
  bought-success:
    enable: true
    text:
      - ''
      - 'Sell successful in amount of {amount} for {price} per item'
      - ''
```
Text also can be an String, just use 1 line of list