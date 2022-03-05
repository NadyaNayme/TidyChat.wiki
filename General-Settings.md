# Messaging Improvements

## Enable Debug Mode

Shows all filtered messages with [TidyChat] and [Debug] tags. Useful for determining if Tidy Chat is properly filtering a message or not. Because the purpose is to debug, this ignores the `Add [TidyChat] tag to modified messages` setting.

## Chat History

When enabled it will filter duplicate messages sent within the past XX messages - where XX messages is the `Number of messages to keep in chat history`. It only filters out exact duplicate messages and it keeps track who sent the message as well. By default it ignores messages the player sends as well. You can select which channels to keep track of - by default only the Emote channels are tracked.

**Important:** Chat History overrides all filters but does not override the whitelist.

## Add [TidyChat] tag to modified messages

Adds a red [TidyChat] tag to let users know a message has been sent by or modified by Tidy Chat. The purpose of the tag is to help the user identify which plugin settings they may need to change or look at.

## Improved /instance

When you join an area with instances you get a big paragraph explaining you have entered an area with instancing, what zone and instance you are in, and how to see the message again using the `/instance` command. This setting removes the explanation about `/instance` and changes the instance messaging to `You are in instance: #`.

## Display current instance in DTR Bar

This will take the instance block number and display it as "Instance: 1/2/3" in the server information bar. Because Tidy Chat works by parsing chat and not by detecting game data it is not always 100% reliably able to remove itself when a user leaves an instance. Using `/instance` will always reliably set the information to the correct value or hide it if the player is no longer in an instance. You can choose to hide the `/instance` message using the `Hide /instance message` setting under the `System->"Not Spam"` settings and the DTR Bar will still work properly.

## Improved Player Commendations

When receiving multiple commendations you are spammed with 1-7 lines of "You have received a player commendation!". With this setting enabled it condenses this into a single line saying "You have earned # player commendations!". The condensed message sends to Dalamud's General Channel - which by default is the *Debug* channel. Make sure to have the channel visible in your chat tab or you will not see the condensed message. The channel can be changed in Dalamud's Settings but it is recommended you leave it to Debug or Urgent.

## Include completed duty in condensed commendations

Adds the name of the completed dungeon or raid to the end of the above message. "You have earned # player commendations *from Sastasha*".

## Improved /Say message for quests

Certain quests require you to /say something near an NPC or area or while targeting an NPC. Sometimes it has some quest flavor text. With this setting enabled it removes the explanation and flavor text and condenses it to `/say what you need to say` so that you may Copy->Paste the message. No more typos, no more accidental capitalization, just copy-paste!

## Automatically copy improved /say messages to clipboard

Instead of requiring you to copy-paste the improved `/say Snae Ling` and similar messages - Tidy Chat will automatically copy the text to your clipboard (including the `/say`) so that all you need to do is paste it into chat and send the message.

## Improved Novice Network join and leave messages

The Novice Network join message is quite lengthy - similar to default `/instance`. This setting reduces the paragraph of text to "You've joined the Novice Network." and for consistency also rewords the leave message to "You've left the Novice Network."

# Uncategorized Filters

## Show "\<arena\> will be sealed off" type messages

See [Issue #14](https://github.com/NadyaNayme/TidyChat/issues/14). This exists for compatibility with Cactbot's RaidBoss plugin. In some instances, mostly Eureka, RaidBoss needs the ability to read the arena messages to determine the start time of a boss and accurately provide a timeline of boss mechanics. While there are likely other incompatibilities caused by Tidy Chat this one is one of the known ones and was added for compatibility.

## Hide "Teleporting to <location>..." Dalamud Debug mesages

When teleporting Dalamud adds a "Teleporting to..." message that is sent to the Dalamud General channel (Debug by default). Because Condensed Commendations also sends to this channel you may end up with unwanted "Teleporting to..." spam in chat. This setting allows you to disable those messages.

## Hide "User has logged out" Free Company messages

It's generally more interesting when an FC member logs in than when they log out (especially since many announce them logging out and say goodbye, etc.). However if you enable Login messages you will also see a bunch of Logout spam - this filter removes that spam.

## Hide "User has logged in" Free Company messages

The purpose of this filter is to be used with the Whitelist feature. You tell Tidy Chat to block both Logins and Logouts and then Whitelist the _specific FC members_ that you care about logging in/out. Useful in reducing spam in large FC's where you really only care if one of your friends logs in and not any of the other 100+ FC members.