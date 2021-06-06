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
In order to get all of the active bars use [UltraBarAPI#getActiveBars()](https://ryandw11.github.io/UltraBar/me/ryandw11/ultrabar/api/UltraBarAPI.html#getActiveBars--)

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