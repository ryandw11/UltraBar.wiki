# API for Ultra Bar.
## Maven
![UltraBar Maven Version](https://www.ryandw11.com/api/repo-badge/maven-releases/me.ryandw11/UltraBar)
```xml
<repositories>
    <repository>
        <id>Ryandw11-Releases</id>
        <url>https://repo.ryandw11.com/repository/maven-releases/</url>
    </repository>
</repositories>

<dependency>
  <groupId>me.ryandw11</groupId>
  <artifactId>UltraBar</artifactId>
  <version>{version}</version>
</dependency>
```
`{version}` is the current version of the plugin, which can be found on the [SpigotMC](https://www.spigotmc.org/resources/ultra-bar.20113/) page.
## Ultra API Class
**Note:** Like Bukkit, none of UltraBar's API is thread safe.
```java
UltraBarAPI bapi = new UltraBarAPI();
```
Gets the api class.
For everything the api contains visit the [Javadocs](https://ryandw11.github.io/UltraBar/)  

## Creating Bars
To create a bar use the [BossBarBuilder](https://ryandw11.github.io/UltraBar/index.html?me/ryandw11/ultrabar/api/BossBarBuilder.html) class. 
```java
BossBarBuilder bbb = new BossBarBuilder(false);
```
Add in all of the values you want the bar to have. The required one are stated on the javadoc page.  
To create the bar use #build() or #buildDead().
```java
BossBarBuilder bbb = new BossBarBuilder(false);
//...
bbb.build();
```
#build() and #buildDead() return the UBossBar class. The UBossBar class is used to manipulate the bar while it is active.
In order to get all of the active bars (being tracked) use [UltraBarAPI#getTrackedBars()](https://ryandw11.github.io/UltraBar/me/ryandw11/ultrabar/api/UltraBarAPI.html#getTrackedBars--)

## Deleting Bars
To delete a bar you now use the following:
```java
UltraBarAPI uba = new UltraBarAPI();
uba.deleteBar(bar);
```

## Bar Terminate Event
```java
@EventHandler
public void onBarTerminate(BarTerminateEvent evt) {
        evt.getBar() // Gets the dead instance of UBossBar
        evt.getReason() //Gets the TerminationReason
}
```
Termination Reasons:
```
BAR_CANCEL - The bar is canceled using /bar cancel, /bar cancelall, or /bar relaod
BAR_TIME_OUT - The bar ran out of time.
OUT_OF_PLAYERS - The bar had no active players
```

## Creating Custom Bar Parameters
In order to create a custom command parameter you can use the [BarParameter](https://ryandw11.github.io/UltraBar/me/ryandw11/ultrabar/api/parameters/BarParameter.html) interface.  
  
Here is an example that dispatches a command when a boss bar terminates:
```java
public class CommandParameter implements BarParameter, Listener {
	
	public CommandParameter (){
		Bukkit.getPluginManager().registerEvents(this, YourPlugin.getPlugin());
	}

	@Override
	public String getPluginName() {
		return "MyPlugin";
	}

	@Override
	public List<String> aliases() {
		List<String> aliases = new ArrayList<>();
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
Then you can use [UltraBarAPI#registerParameter](https://ryandw11.github.io/UltraBar/me/ryandw11/ultrabar/api/UltraBarAPI.html#registerParameter-me.ryandw11.ultrabar.api.parameters.BarParameter-) to register your custom parameter with the plugin.

