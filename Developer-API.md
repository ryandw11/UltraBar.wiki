# API for Ultra Bar.
## Maven
```xml
<repositories>
	<repository>
		<id>jitpack.io</id>
		<url>https://jitpack.io</url>
	</repository>
</repositories>
<dependency>
	<groupId>com.github.ryandw11</groupId>
	<artifactId>UltraBar</artifactId>
	<version>44b208de62</version>
        <scope>provided</scope>
</dependency>
```
## Gradle
```gradle
repositories {
	maven { url 'https://jitpack.io' }
}
dependencies {
	implementation 'com.github.ryandw11:UltraBar:44b208de62'
}
```
## Ultra API Class
```java
UltraBarAPI bapi = new UltraBarAPI();
```
Gets the api class.
For everything the api contains visit the [Javadocs](https://ryandw11.github.io/UltraBar/)  

## Creating Bars
To create a bar use the [BossBarBuilder](https://ryandw11.github.io/UltraBar/me/ryandw11/ultrabar/api/bars/BossBarBuilder.html) class. 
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