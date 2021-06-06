# Table of Contents
- [World Guard Region](#world-guard-region)
- [Events](#events)
- [Announcements](#announcements)
# Overview
```yaml
config_version: 1
############################################################
#                        UltraBar                          #
############################################################
#bstats is where data is sent. https://bstats.org/plugin/bukkit/UltraBar .
#Here is some more information on it like what it collects and how to disable it all together and not just for this plugin.
# https://bstats.org/getting-started
bstats: true
#If the plugin should check for updates. It will not if set to false. (Note: The plugin does not automatically update.)
update_checker: true
#Note time is in seconds!
WorldGuardRegion:
    Enabled: true
    Message: '&6<< &b%region% &6>>'
    Message2: '&b%region% &3<<>> &6and &c%number%&6 more.'
############################################################
#                     Event Messages                       #
############################################################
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
        
OnDeath:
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
        
OnCommand:
    list:
        - examplecmd
    examplecmd:
        BossBar:
            Message: '&6You ran a command!'
            Color: 'green'
            Time: 10
            Style: '6'
            Health: 1
        ActionBar:
            Message: '&6ActionBars can be used&6!'
        Title:
            Message: '&6Along with titles.&6'
            SubTitle: '&bThese support placeholderapi!'
            fadein: 5
            fadeout: 5
            time: 20
################################################################
#                        Anouncements                          #
################################################################
BossBarMessages:
  Enabled: true
  World_Whitelist_Enabled: false
  Random_Order: false
  No_Progress: false
  World_Whitelist:
    - world
  Messages:
    Message1:
      Message: '&1BossBar #1'
      Color: 'green'
      Style: '6'
      Time: 10
    Message2:
      Message: '&2BossBar #2'
      Color: 'blue'
      Style: '6'
      Time: 10
    Message3:
      Message: '&3BossBar #3'
      Color: 'red'
      Style: '6'
      Time: 10
Title_Announcements:
    Enabled: false
    Random_Order: false
    Number_Of_Messages: 3
    Time: 20
    1:
        Message: '&6Message 1&6'
        SubTitle: '&bMeassage 1'
        fadein: 5
        fadeout: 5
        time: 20
    2:
        Message: '&6Message 2&6'
        SubTitle: '&bMessage 2'
        fadein: 5
        fadeout: 5
        time: 20
    3:
        Message: '&6Message 3&6'
        SubTitle: '&bMessage 3'
        fadein: 5
        fadeout: 5
        time: 20
Action_Announcements:
    Enabled: false
    Random_Order: false
    Number_Of_Messages: 3
    Time: 10
    1:
        Message: 'Message 1'
    2:
        Message: 'Message 2'
    3:
        Message: 'Message 3'
```
## Bstats
`bstats: true`  
This option allows you to disable bstats.
## Update Checker
`update_checker: true`  
This option allows you to disable the update checker.  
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
# Events
## On Join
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
## On death
```yaml
OnDeath:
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
Functions the same as the onjoin.
## On Command
```yaml
OnCommand:
    list:
        - examplecmd
    examplecmd:
        BossBar:
            Message: '&6You ran a command!'
            Color: 'green'
            Time: 10
            Style: '6'
            Health: 1
        ActionBar:
            Message: '&6ActionBars can be used&6!'
        Title:
            Message: '&6Along with titles.&6'
            SubTitle: '&bThese support placeholderapi!'
            fadein: 5
            fadeout: 5
            time: 20
```
This event works differently than the others. In this one in order to enable and disable the components you need to add or remove them from the configuration. There is also a `list:`. That is used for listing the commands.
```yaml
list:
    - examplecmd
```
This is the list of commands. The values must match the subcategory you have set under OnCommand. Ex: `examplecmd:`.   
The components work like all of the other events just without and enable option. Here is an example of what this could look like:
```yaml
OnCommand:
    list:
        - help
        - spawn
    help:
        BossBar:
            Message: '&6You asked for help!'
            Color: 'green'
            Time: 10
            Style: '6'
            Health: 1
    spawn:
        Title:
            Message: '&6Teleported to:'
            SubTitle: '&bSpawn!'
            fadein: 5
            fadeout: 5
            time: 20
```
**Note: all commands will always be lowercase**
## Boss Bar Messages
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
# Announcements
## Boss Bar Messages
Boss Bar Messages is an announcement system for boss bars. You can add as many messages as you want.
```yaml
BossBarMessages:
  Enabled: true
  World_Whitelist_Enabled: false
  Random_Order: false
  No_Progress: false
  World_Whitelist:
    - world
  Messages:
    Message1:
      Message: '&1BossBar #1'
      Color: 'green'
      Style: '6'
      Time: 10
    Message2:
      Message: '&2BossBar #2'
      Color: 'blue'
      Style: '6'
      Time: 10
    Message3:
      Message: '&3BossBar #3'
      Color: 'red'
      Style: '6'
      Time: 10
```
`Enabled: true`  
Whether or not there will be boss bar announcements.   
`World_Whitelist_Enabled: false`  
If the world whitelist is enabled.    
`Random_Order: false`  
If the messages play in a random order. **Note: works best with more than 3 messages.**  
`No_Progress: false`  
Setting this option to true will make the boss bars not count down.  
```yaml
World_Whitelist:
    - world
```   
When enabled it is the list of worlds that the messages show up in.    
  
```yaml
Message1:
  Message: '&1BossBar #1'
  Color: 'green'
  Style: '6'
  Time: 10
```
`Message1:`  
This is the name of the message. You can put anything here as long as it is unique from the other message.  
`Message: '&1BossBar #1'`  
The message that will be displayed.  
`Color: 'green'`  
The color of the boss bar.  
`Style: '6'`  
The style of the boss bar.  
`Time: 10`  
 The time in seconds that the message remains on screen.  
## Title Announcements
```yaml
Title_Announcements:
    Enabled: false
    Random_Order: false
    Number_Of_Messages: 3
    Time: 20
    1:
        Message: '&6Message 1&6'
        SubTitle: '&bMeassage 1'
        fadein: 5
        fadeout: 5
        time: 20
    2:
        Message: '&6Message 2&6'
        SubTitle: '&bMessage 2'
        fadein: 5
        fadeout: 5
        time: 20
    3:
        Message: '&6Message 3&6'
        SubTitle: '&bMessage 3'
        fadein: 5
        fadeout: 5
        time: 20
```
## Action Announcements
```yaml
Action_Announcements:
    Enabled: false
    Random_Order: false
    Number_Of_Messages: 3
    Time: 10
    1:
        Message: 'Message 1'
    2:
        Message: 'Message 2'
    3:
        Message: 'Message 3'
```