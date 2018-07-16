# Overview
```yaml
############################################################
#                        UltraBar                          #
############################################################
#bstats is where data is sent. https://bstats.org/plugin/bukkit/UltraBar .
#Here is some more information on it like what it collects and how to disable it all togeather and not just for this plugin.
# https://bstats.org/getting-started
bstats: true
#Note time is in seconds!
WorldGuardRegion:
    Enabled: true
    Message: '&6<< &b%region% &6>>'
    Message2: '&b%region% &3<<>> &6and &c%number%&6 more.'
OnJoin:
    BossBar:
        Enabled: true
        Message: '&6Welcome Back &5{player}&6!'
        Color: 'green'
        Time: 10
        Style: '6'
        Health: 1
    Title:
        Enabled: true
        Message: '&6Welcome Back &5{player}&6'
        SubTitle: '&bto the best server ever!'
        fadein: 5
        fadeout: 5
        time: 20
    ActionBar:
        Enabled: true
        Message: '&6Welcome Back &5{player}&6!'
    BossBarMessages:
        Enabled: true
        Time: 10
        Number_Of_Messages: 3
        1:
            Message: '&1BossBar #1'
            Color: 'green'
            Style: '6'
        2:
            Message: '&2BossBar #2'
            Color: 'blue'
            Style: '6'
        3:
            Message: '&3BossBar #3'
            Color: 'red'
            Style: '6'
```
## Bstats
`bstats: true`  
This option allows you to disable bstats.
# World Guard Region
Note: This option requires world guard to be installed.
```yaml
WorldGuardRegion:
    Enabled: true
    Message: '&6<< &b%region% &6>>'
    Message2: '&b%region% &3<<>> &6and &c%number%&6 more.'
```
`Enabled: true`  
This means that the worldguard region actionbar will display.  
`Message: '&6<< &b%region% &6>>'`  
This is what the action bar will say. (The %region% is replaced by the region name)  
`Message2: '&b%region% &3<<>> &6and &c%number%&6 more.'`  
This is what will be sent if there are multiple regions in that area. (%number% will be replaced by the number of regions in the area)  
# On Join
```yaml
OnJoin:
    BossBar:
        Enabled: true
        Message: '&6Welcome Back &5{player}&6!'
        Color: 'green'
        Time: 10
        Style: '6'
        Health: 1
    Title:
        Enabled: true
        Message: '&6Welcome Back &5{player}&6'
        SubTitle: '&bto the best server ever!'
        fadein: 5
        fadeout: 5
        time: 20
    ActionBar:
        Enabled: true
        Message: '&6Welcome Back &5{player}&6!'
```
## Boss Bar
```yaml
BossBar:
   Enabled: true
   Message: '&6Welcome Back &5{player}&6!'
   Color: 'green'
   Time: 10
   Style: '6'
   Health: 1
```
`Enabled: true`  
This is if a join boss bar will be shown.  
`Message: '&6Welcome Back &5{player}&6!'`  
The message that will be displayed on the bar.  
`Color: 'green'`  
The bar color.  
`Time: 10`  
The amount of time in seconds that the bar will remain on screen.  
`Style: '6'`  
The style type of the bar. (See the style types for more info)  
`Health: 1`  
How much health the bar has to start off with. (1 means full and 0.5 means half).  
Note: Decimals between 1 and 0 work.  
## Title
```yaml
Title:
   Enabled: true
   Message: '&6Welcome Back &5{player}&6'
   SubTitle: '&bto the best server ever!'
   fadein: 5
   fadeout: 5
   time: 20
```
`Enabled: true`  
Whether or not the title displays on join.  
`Message: '&6Welcome Back &5{player}&6'`  
The message that will be displayed on the primary line.  
`SubTitle: '&bto the best server ever!'`  
The message that will be displayed on the secondary line.  
`fadein: 5`  
How long it takes for the title to fade in.  
`fadeout: 5`  
How long it takes for the title to fade out.  
`time: 20`  
How long it remains on screen in ticks. (20 ticks = 1 second).  
## Action Bar
```yaml
ActionBar:
    Enabled: true
    Message: '&6Welcome Back &5{player}&6!'
```
`Enabled: true`  
Whether or not the actionbar displays on join.  
`Message: '&6Welcome Back &5{player}&6!'`  
The message that will be shown. ({player} will be replaced by the player name.)  
# Boss Bar Messages
Boss Bar Messages is an announcement system for bossbars. You can add as many messages as you want.
```yaml
BossBarMessages:
        Enabled: true
        Time: 10
        Number_Of_Messages: 3
        1:
            Message: '&1BossBar #1'
            Color: 'green'
            Style: '6'
        2:
            Message: '&2BossBar #2'
            Color: 'blue'
            Style: '6'
        3:
            Message: '&3BossBar #3'
            Color: 'red'
            Style: '6'
```
`Enabled: true`  
Whether or not there will be boss bar announcements.   
`Time: 10'`   
The time in seconds of how long each announcement will remain on screen.   
`Number_Of_Messages: 3`   
How many messages you have. **(Must match the number that you have in the config below!)**  
```yaml
1:
    Message: '&1BossBar #1'
    Color: 'green'
    Style: '6'
```
`1:`  
The current message id. **(Note: The id's must be in numerical order. Random numbers or words are not allow.)**  
`Message: '&1BossBar #1'`  
The message that will be displayed.  
`Color: 'green'`  
The color of the boss bar.  
`Style: '6'`  
The style of the boss bar.  