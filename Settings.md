![image](https://user-images.githubusercontent.com/4567166/167995378-3b4e1b0d-f772-48b6-8977-8bf136a26f35.png)

Each filter has options in the `Advanced` tab that allow you to further override Tidy Chat's default whitelist settings and fine-tune which messages you do and do not wish to see. If Tidy Chat is blocking a message that you believe to be useful - file an issue to have a setting added to unfilter the message. Due to how Tidy Chat works - all messages within an enabled Channel Filter are blocked-by-default and only whitelisted messages are allowed into the Game Chat.

## Filter System spam

This setting blocks all messages from the `System Messages` Log Filter except those that have been whitelisted by Tidy Chat. There are additional filter options in the `Advanced` tab under `System`.

## Filters Progress spam

This setting blocks all messages from the three kinds of `Progression Messages` Log Filters except those that have been whitelisted by Tidy Chat. There are additional filter options in the `Advanced` tab under `Progress`.

## Filter Loot roll spam

This setting blocks all messages from the two kinds of `Loot Messages` Log Filters except those that have been whitelisted by Tidy Chat. There are additional filter options in the `Advanced` tab under `Loot/Obtain`.

## Filter Obtained item spam

This setting blocks all messages from the `Loot Notices` Log Filter except those that have been whitelisted by Tidy Chat. There are additional filter options in the `Advanced` tab under `Loot/Obtain`.

## Filter Crafting spam

This setting blocks all messages from the two kinds of `Synthesis Messages` Log Filters except those that have been whitelisted by Tidy Chat. There are additional filter options in the `Advanced` tab under `Crafting/Gathering`.

## Filter Gathering spam

This setting blocks all messages from the `Own Gathering Messages` and `Others' Fishing Messages` Log Filters except those that have been whitelisted by Tidy Chat. There are additional filter options in the `Advanced` tab under `Crafting/Gathering`.

## Emote Filters

![image](https://user-images.githubusercontent.com/4567166/167996418-1bfb6848-db8c-47bc-a6c7-a245edb3d7b7.png)

### Filter emote spam

Disables all emote messages that do not include your character name.

### Filter custom emote spam

Disables any emote message sent through `/em` that includes your character name.

### Filter emotes used by yourself

Disabled the emote text when you use an emote - but not if an emote is used while targeting you.

## Improved Messages

![image](https://user-images.githubusercontent.com/4567166/167996655-7377069f-ae98-4255-b889-b3b8b164065d.png)

### Add [TidyChat] tag to any modified messages

This is enabled by default so that users know which messages have been modified from their original text or are messages that originate from Tidy Chat itself. This way users can more easily find the plugin responsible for the modification or sent message. It is recommended you leave this setting enabled - but you may disable it if you wish.

### Improved /instance messaging

Changes the `/instance` message that is sent to the Game Chat when you join an instanced area into a minified version that simply tells you which instance you are in.

### Display current instance in DTR Bar

When in an instanced region will display the 1/2/3 instance number in the DTR Server Bar area.

### Improved Player Commendations

Hides the `You received a player commendation!` messages and tallies the total commendations received - then sends a single message telling you how many commendations you earned if you earned any commendations.

### Include completed duty with commendations message

Adds the last completed duty name to the `Improved Player Commendations` message. It is not always specific for Guildhests and PvP zones but should be accurate for all Dungeons, Trials, and Raids.

### Improved /say message for quests

This will reword the chat message that notifies you that you need to `/say` something to an NPC into a message that is easy to highlight and copy/paste.

### Automatically copy improved /say message to clipboard

If the `Improved /say message for quests` setting is enabled - this setting will automatically copy the text to your clipboard. It is disabled by default because copying text to people's clipboards without them knowing is a huge UX violation that I refuse to do.

### Improved Novice Network join and leave messages

Transforms the paragraph-long join message into a single line and rewords the parting message to similar verbiage as the improved join message.

## Enable Tippy IPC

When the `Tippy` plugin is installed - Tidy Chat will add a few tips of its own!

## Hide ko-fi button

Hides the `Support on Ko-Fi` button from the configuration settings. This is mostly so that users may avoid misclicking the button and being taken to a donation page but also just as a matter of principle - users should be able to turn off something that could be seen as "begging for donations".
