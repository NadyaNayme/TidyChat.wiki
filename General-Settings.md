# Messaging Improvements

## Enable Filters

Turns off Tidy chat filters when disabled. This setting should always be left on unless testing or debugging filters. This does the equivalent of uninstalling Tidy Chat by preventing all functionality - including disabling Messaging Improvements.

## Improved /instance

When you join an area with instances you get a big paragraph explaining you have entered an area with instancing, what zone and instance you are in, and how to see the message again using the `/instance` command. This setting removes the explanation about `/instance` and changes the instance messaging to `You are in instance: #`.

## Condensed Commendations

When receiving multiple commendations you are spammed with 1-7 lines of "You have received a player commendation!". With this setting enabled it condenses this into a single line saying "You have earned # player commendations!". The condensed message sends to Dalamud's General Channel - which by default is the *Debug* channel. Make sure to have the channel visible in your chat tab or you will not see the condensed message. The channel can be changed in Dalamud's Settings but it is recommended you leave it to Debug or Urgent.

## Include completed duty in condensed commendations

Adds the name of the completed dungeon or raid to the end of the above message. "You have earned # player commendations *from Sastasha*".

## Improved /Say message for quests

Certain quests require you to /say something near an NPC or area or while targeting an NPC. Sometimes it has some quest flavor text. With this setting enabled it removes the explanation and flavor text and condenses it to `/say what you need to say` so that you may Copy->Paste the message. No more typos, no more accidental capitalization, just copy-paste!

# Uncategorized Filters

## Hide "Teleporting to <location>..." Dalamud Debug mesages

When teleporting Dalamud adds a "Teleporting to..." message that is sent to the Dalamud General channel (Debug by default). Because Condensed Commendations also sends to this channel you may end up with unwanted "Teleporting to..." spam in chat. This setting allows you to disable those messages.

## Hide "User has logged out" Free Company messages

It's generally more interesting when an FC member logs in than when they log out (especially since many announce them logging out and say goodbye, etc.). However if you enable Login messages you will also see a bunch of Logout spam - this filter removes that spam.