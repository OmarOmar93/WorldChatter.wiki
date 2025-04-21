### Welcome to WorldChatter's Feature documentation!
This is where everyone can learn and know what are the features that are available on WorldChatter!

# Built-in Features

## Custom Formatter
The main power of WorldChatter. This allows you to customize messages like never before, adding default formats and format to each player or each permission! With MiniMessage and PlaceholderAPI Supported!
```yml
ChatFormat:
  enabled: true
  FormatSettings: # the slash will represent each mode for better understanding.
    DefaultFormat: "[%player_place%] %player_name%: " # Default Format to use
    Mode: 1 # 1 represents permissions mode / 2 represents player mode
    Formats:
      "control":
        name: "worldchatter.control" # permission name / player name
        format: "&a- WorldChatter Controller - &r%player_name%: &r" # format result from permission / - - from player
      "op":
        name: "*"
        format: "&a- Overpowered -> %player_name%: &r"
# If you're on player mode here is a small example
#    steve:
#      name: "steve" # permission name / player name
#      format: "&b%player_name%: &r" # format result from permission / - - from player
```
`Mode` presents player mode which makes a format to specific players / permissions mode which makes a format to specific permissions

## Aliases
This is where it takes WorldChatter's PlaceHolder to a new level!<br/>
if you want to customize how to return the placeholders like players & places, now you can with 2 new placeholders!<br/> 
`{player_place}` and `{player_name}`
```yml
aliases:
  enabled: true
  place:
    world: "&aOverworld&r"
  player:
    OmarOmar93: "<gradient>OmarOmar93</gradient> &o&eTest Omar Yes"
```
This if you want to get the player's place for an example but it returns just "World" you can change it to whatever you like!<br/>
Same goes to player's names!<br/>
It doesn't support PlaceholderAPI's Placeholders, but it works with it, well you're already editing a placeholder 💀 

## Channels
Introducing the new **Channels** Feature!
Add Places or Players **or both if you would like!** Into each other and priortize them from top to bottom according to the importance of each channel!
```yml
GlobalSending: true
channels:
  admin:
    players:
      - "OmarOmar93"
      - "HoneySalted"
      - "Notch"
    places:
      - "World"
      - "Lobby"
  main:
    places:
      - "world"
      - "world_nether"
      - "world_the_end"
```

## Debug Mode - (Implemented in Channels only Currently)
The New Debug mode is what prints out more information about WorldChatter! like, Warnings, Errors and infos for each action happening inside the plugin!

```yml
debug:
  enabled: true
  info: "&7[&9WorldChatter Debugger &r| Info&7]&r "
  warning: "&7[&9WorldChatter Debugger &r| &eWarning&7]&e "
  error: "&7[&9WorldChatter Debugger &r| &4Error&7]&4 "
```

## Anti-Swear
This helps to prevent any sensitive or inappropriate words from your chat to help it keep it clean 😉
### BlackList
Where you can add your custom words to block using the Anti-Swear!
```yml
AntiSwear: # Blocks any negative words from the player's message. - (it's bypassable for people with "worldchatter.bypass.antiswear" permission)
  enabled: true
  sensitivity: 80 # Sensitivity threshold (percentage)
  minimum: 2 # minimum characters to detect
  blacklist: # add other words to the blacklist
    - "word"
    - "word2"
```

### Whitelist
Where you can prevent some words from getting blocked by the Anti-Swear!
```yml
AntiSwear: # Blocks any negative words from the player's message. - (it's bypassable for people with "worldchatter.bypass.antiswear" permission)
  enabled: true
  sensitivity: 80 # Sensitivity threshold (percentage)
  minimum: 2 # minimum characters to detect
  blacklist: # add other words to the blacklist
    - "word"
    - "word2"
  whitelist: # whitelists the current blocked words
    - "im not adding a swear word"
```
`sensitivity` This lets you know the threshold of the Anti-Swear's sensitivity like if you put 80% it will use only 20% it works in a reverse way<br/>
`minimum` This is basically the minimum characters to let the Anti-Swear Detect!<br/>
You can find this feature's configuration located in `security.yml` file!
 
## Anti-Repeat
This prevents players into repeating the same words or letters over and over again.
```yml
AntiRepeat: # Prevents users from sending the same message
  enabled: true
  messageLimit: 2 # Amount of stored messages
  sensitivity: 20  # Sensitivity threshold (percentage)
```
`messageLimit` Maximum amount of messages to save to check for the repetition.<br/>
`sensitivity` This lets you know the threshold of the Anti-Repeat's sensitivity like if you put 80% it will use only 20% it works in a reverse way<br/>



## Anti-ADs
This prevents any player from sending URLs or IPs to the chat to avoid advertising!
```yml
AntiADS: true # Any Ads from the player's message is blocked. (it's bypassable for people with "worldchatter.bypass.antiads" permission)
```
You can find this feature located in `security.yml` file!

## Anti-Spam
This lets each player send a message every few seconds to prevent the player from intentional spamming!
```yml
AntiSpam: 1 # Cooldowns the chat according to the number of seconds. (it's bypassable for people with "worldchatter.bypass.antispam" permission)
```
You can this feature located in `security.yml` file!

## Anti-Caps
This helps to prevent the player from sending large Uppercapped Messages in the chat!
```yml
AntiCaps:
  enabled: true
  maxletters: 3 # minimum Capped letters per word
  maximum: 2 # minimum detected words to block
```
`maxletters` This means when the player has more than minimum words to detect if the capped letters exceed the provided number<br/>
`maximum` This will start to detect if it detects more than the added input of number is detect in the chat<br/>
You can this feature located in `security.yml` file!

## Configurable Messages!
### Detection Messages!
```yml
DetectedMessage: "&c%player_name%'s message got detected by the following flags &e[%flags%] \n----------> &6%message%" # Change how the detection message is sent
DetectedPlayerMessage: "&cYou have been detected by the following flags &e[%flags%]" # Changes how the message is sent to the player (set it to "" if you don't want to send it)
```
`DetectedMessage` This will be sent to the staff and console if any player is detected by one of the detectors [Anti-Swear, Anti-ADs]<br/>
`DetectedPlayerMessage` This will be sent to the player who caused these detections<br/>
`%flags%` presents the detected flags in the message<br/>

### Other Messages!
```yml
SpamMessage: "&cYour message is blocked by the &eAnti-Spam\n&7Remaining time: %duration% seconds" # Changes how the anti-spam message is sent (set it to "" if you don't want to send it)
ChatClearMessage: "&eThe Chat has been cleared by &a%sender%" # Changes how the cleared chat message gets sent
NoPermissionMessage: "&eYou're not allowed to use this command!"
```
`SpamMessage` This sends when a player is trying to send while he is still at the cooldown queue %duration% time remaining in seconds.<br/>
`ChatClearMessage` This sends when a staff or the console execute a console clear chat command `wc clear` to all players to let them know.<br/>
`NoPermissionMessage` This sends to the player if the player doesn't have the required permissions to execute commands in the plug-in!.<br/>

### Switch Messages!
This is for Bungee & Velocity it lets the players know or the whole server who switched from the previous server to a new server or vice versa
```yml
# This switch message is only available for both bungeecord & velocity
SwitchSettings:
  enabled: true
  global: true # false is just the current server & previous server / true all the servers
  premessage: "&a%player_name% &ehas switched from &6%previous_server% &eto &f%current_server%"
  comessage: "&a%player_name% &ehas arrived from &6%previous_server%"
```
`premessage` sends to the previous server!<br/>
`comessage` sends to the current server!<br/>
All of these features are located in `messages.yml` file!
## Chat Locking
This allows the staff/console to lock the chat from chatting or unlock it using `wc lock`!
```yml
ChatLockMessage:
  enabled: true
  public: true # TRUE | Shows the message to everyone or FALSE | just the sender
  locked: "&eThe Chat is now &cLOCKED &eby &a%sender%"
  unlocked: "&eThe Chat is now &aUNLOCKED &eby &a%sender%"
  currently: "&eThe Chat is Currently &clocked"
```
`public` It will show the message to every all players to the server or just the sender!<br/>
`locked` The message that will send to the player if the chat has been locked!<br/>
`unlocked` The message that will send to the player if the chat has been unlocked!<br/>
`currently` It will send to the player if the player is trying to send while the chat is locked!

You can find this feature's configurations in `place.yml`

## Custom Join and Quit System!
This changes how the join and quit message operate you can make a custom join message to all players and special join messages to players who are in the server with special permissions! (Same goes to quit message)
```yml
Join:
  enabled: true
  level: 1 # 1 is just current place / 2 the whole server
  place: "world" # place to send the message
  message: "&a%player_name% &fhas joined the game!"
  permmode: true # Checks to use the permissions mode to send messages / disabled will use default message
  permissions:
    "admin":
      permissions: [ "worldchatter.control", "*" ]
      message: "&a%player_name% &fhas joined the game\n<click:run_command:/tp %player_name%><hover:show_text:'&aClick to teleport to %player_name%'>&e[Teleport to %player_name%]</click>"

Quit:
  enabled: true
  level: 1 # 1 is just current place / 2 the whole server
  place: "world" # place to send the message - type %place% to make it the last player's place
  message: "&a%player_name% &fhas left the game!"
  permmode: false # Checks to use the permissions below to show a different message or no!
  permissions:
    "admin":
      permissions: [ "worldchatter.control", "*" ]
      message: "&a%player_name% &fhas left the game &8You have nothing to do to that player :P"
```
You can find this feature's configurations in `system.yml` file!

## Notifications
This enables you to change how to edit the notification sound!
```yml
notification:
  enabled: true
  staff: # notification detection for staff
    sound: "BLOCK_NOTE_BLOCK_PLING" # the sound to play as the notification you can find it here by https://helpch.at/docs/SERVER_VERSION_GOES_HERE/index.html?org/bukkit/Sound.html
    volume: 1 # volume of the sound
    pitch: 1 # pitch of the sound
  player: # notification detection to the player
    sound: "BLOCK_NOTE_BLOCK_PLING"
    volume: 1
    pitch: 1
```
`staff` presents a custom sound to staff when a detection is found!<br/>
`player` presents it's own custom sound when a player caused a detection!

You can find this feature's configurations in `player.yml` file!

## Texts Replacement!
Allows you to get custom texts or shortcuts to send in the chat! like `:skull:` -> 💀 
```yml
texts: # Replaces a certain text with another text
  enabled: true
  messages:
    "heart":
      text: "<3"
      replace: "❤"
      perm: false # if player has permission 'worldchatter.admintext'
    "star":
      text: ":star:"
      replace: "✮"
      perm: false
```
You can find this feature's configurations in `texts.yml` file!

## User Mentioning
Allows you to mention users with a prefix of your choice!
```yml
UserMention:
  enabled: true
  prefix: '@' # prefix character to mention the user with @omaromar93
  format: "&a%player_name%"
  sound:
    name: "BLOCK_NOTE_BLOCK_PLING"
    volume: 1
    pitch: 1
```

`prefix` A Character to use to mention users in the chat!<br/>
`format` how it will display the mentioned user in the chat<br/>
`sound` how it will player the sound to the mentioned user`

You can find this feature's configurations in `player.yml` file!

# Other Configurations!

## Global Chat
allows to send the message to every world/server!
```yml
GlobalChat: false # makes the message visible to every place
```

## Blacklist
Prevents most places from using WorldChatter!
```yml
BlackList: # disallow worlds from getting checked by the plugin
  enabled: true
  places: # worlds that are blacklisted
    - "world_the_end"
```
Both of these are located in `place.yml` file!

## ASWLocation
This is used for people who want to customize words and etc, This is where you add the link to let WorldChatter use as an already available package to use 

```yml
ASWLocation: "https://raw.githubusercontent.com/OmarOmar93/WCVersion/main/profanity_list.txt"
```

You can also add your own words or make new URLs or links to add ur own custom words to detect everytime WorldChatter opens!

This Configuration is available in `system.yml` file!

## Development Updates
This allows for users to receive updates about the development builds of WorldChatter!
```yml
DevelopmentUpdates: false # Sends an update alert for the dev versions of WorldChatter!
```
This Configuration is available in `system.yml` file!

## MiniMessage Player Formatting
This allows Players to use MiniMessage's Format in chat!
```yml
MiniMessage: false # Allows players to use the MiniMessage Format in chat!
```
This Configuration is available in `player.yml` file!

# Addons
## WorldCaster

### Timed Broadcast
This allows to automatically send different messages to different places!
```yml
broadcast:
  enabled: false
  shufflemessages: true # each player has a different message false will make the same message to all players
  places: # represents Worlds in bukkit/spigot but in bungeecord it represents servers!
    "world": # enter the place name here
      messages: ["Message 1", "Message 2", "Message 3"] # messages for the place
      timer: 10 # how long will it take to send!
      randomized: true # randomize from range of 0 to number you added in timer
```
`enabled` Enable and disable the Timed Broadcast Feature!<br/>
`shufflemessages` This gives each player a different message in the same place if disabled it will send the same message to all players from the respective place<br/>
`messages` This is a list of messages that would send in the following place name provided above it!<br/>
`timer` Seconds to take to send a message to the specified place!<br/>
`randomized` it will randomly select from 0 to the specified second in the `timer`<br/>

### Broadcast Command
You can use both `broadcast` or `bc` or `b` to broadcast a message to all players in all places! with MiniMessage Support!<br/>
You can change it's prefix from the config!
```yml
prefix: "&a[WorldCaster]&r "
```


# MiniMessage
Minimessage is a format library allows you to customize the messages and chat easier than ever!
You can head to [This link!](https://docs.advntr.dev/minimessage/format.html) to know how to use it with WorldChatter!
It's built-in into WorldChatter by Default! from 1.7.X -> latest!

# Permissions
### worldchatter.admintext
This enables you in Text Replacement to use special replacements that is only accessible for the player with this permission
```yml
texts: # Replaces a certain text with another text
  enabled: true
  messages:
    "heart":
      text: "<3"
      replace: "❤"
      perm: false # anyone can use it
    "star":
      text: ":star:"
      replace: "✮"
      perm: true # players with the permission only who can use it
```

### worldchatter.control
This enables you to use the `wc` or `worldchatter` Command!

### worldchatter.bypass.* 
This makes the player undetectable depending on what you're using<br/>
`worldchatter.bypass.antiads` Bypasses the Anti-ADs detection<br/>
`worldchatter.bypass.anticaps` Bypasses the Anti-Caps detection<br/>
`worldchatter.bypass.antispam` Bypasses the Anti-Spam detection<br/>
`worldchatter.bypass.antiswear` Bypasses the Anti-Swear detection<br/>
`worldchatter.bypass.chatlock` Chat while the chat is locked<br/>



