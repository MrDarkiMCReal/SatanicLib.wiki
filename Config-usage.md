To create a config file you have to create new Object of Configs class.
```
public class MyPlugin extends JavaPlugin {
    public static Configs config;
    public static Configs configSaves;

    @Override
    public void onEnable() {
        config = new Configs(this,"config");
        configSaves = new Configs(this,"saves");

    }
}
```
Once you did that you can use some built-in methods and methods from FileConfiguration class (ConfigurationSection) by using config.get() command
```
    public void sendKeyedMessage(Player player, String key){
        String keyedText = config.getKeyedText(key);
        player.sendMessage(keyedText);
        config.get().getString(messages.done);
    }
```