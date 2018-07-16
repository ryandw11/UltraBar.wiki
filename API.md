# API for Ultra Bar.

```java
UltraBarAPI bapi = new UltraBarAPI();
```
Get the api class.

```java
bapi.sendTitle(Player p, String title, String subtitle, int fadein, int time, int fadeout);
```
Send a title.  
```java
bapi.sendActionBar(Player p, String message);
```
Send an actionbar.  
```java
bapi.sendBossBar(Player p, String message, BarColor color, BarStyle bstyle, int time, double progress);

bapi.sendBossBar(Collection<Player> p, String message, BarColor color, BarStyle bstyle, int time, double progress);
```
Send a boss bar message to a player or a group of players. (Note these bars will countdown)  
```java
bapi.sendBossBarNoCountDown(Collection<Player> p, String message, BarColor color, BarStyle bstyle, int time, double progress);
```
Send a boss bar message without any countdown.  
```java
bapi.getActiveBars(); //Returns List<BossBar>
```
Get currently active bars.  
**API Note**: This only returns the group bars and not the single player bars.