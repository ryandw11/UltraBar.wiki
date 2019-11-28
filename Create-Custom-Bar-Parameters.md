To create custom bar parameters you need to implement BarParameters and add in the unimplements methods.
```java
import me.ryandw11.ultrabar.api.BossBarBuilder;
import me.ryandw11.ultrabar.api.parameters.BarParameter;

public class ExampleParameter implements BarParameter{

	@Override
	public String getPluginName() {
		return "UltraBar";
	}

	@Override
	public List<String> aliases() {
		return Arrays.asList("par", "parameter");
	}

	@Override
	public String tab() {
		return "par";
	}

	@Override
	public void barCreation(String value, BossBarBuilder barBuilder, CommandSender creator) {
		//Do Stuff
	}

}
```

### getPluginName()
Get plugin name needs to return your plugin name. (It is used when `/ultrabar hooks` command is called)
### aliases()
Needs to return a list of keys for your parameter
### tab()
Needs to return a string that will be shown in tab complete
### barCreation()
Called when your parameter is used.
## Registering the Parameter
```java
UltraBarAPI uapi = new UltraBarAPI();
uapi.registerParameter(new ExampleParameter());
```
## Full Example:
```java
public class CommandParameter implements BarParameter, Listener {
	
	public CommandParameter (){
		Bukkit.getPluginManager().registerEvents(this, UltraBar.plugin);
	}

	@Override
	public String getPluginName() {
		return null;
	}

	@Override
	public List<String> aliases() {
		List<String> aliases = new ArrayList<String>();
		aliases.add("command");
		aliases.add("cmd");
		return aliases;
	}

	@Override
	public void barCreation(String value, BossBarBuilder bar, CommandSender creator) {
		if(!creator.hasPermission("ultrabar.bar.command")) {
			creator.sendMessage(ChatColor.RED + "You do not have permission to set a command for the bar.");
			return;
		}
		bar.setData("ubcmd", value);
	}
	
	@EventHandler
	public void onBarTerminate(BarTerminateEvent evt) {
		if(!evt.getBar().containsKey("ubcmd")) return;
		if(evt.getReason() == TerminationReason.BAR_TIME_OUT) {
			Bukkit.dispatchCommand(Bukkit.getConsoleSender(), evt.getBar().getData("ubcmd").trim());
			UltraBar.plugin.getLogger().info("Ultra Bar has ran the command: " + evt.getBar().getData("ubcmd"));
		}
	}

	@Override
	public String tab() {
		return "cmd";
	}

}
```