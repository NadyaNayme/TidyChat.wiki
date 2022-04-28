## How Tidy Chat Works

Tidy Chat does not filter specific messages. Please repeat after me: Tidy Chat does not work by filtering specific messages. There are 12,000+ unique game messages and blocking them all individually is a fool's errand. Tidy Chat works by _blocking all received messages_ and allowing specific messages through that match the whitelist filters.

If Tidy Chat is blocking a message you consider to be useful - please request for a filter to be added by opening a Github issue or submitting feedback. Including the _exact message text_ is extremely helpful and will increase the likelihood of the filter being added quickly.

In addition, Tidy Chat works by checking received messages against dozens of handwritten Regex and Substring checks. Tidy Chat does not read from game data and in some cases even goes _out of its way_ to avoid reading from game data. This is by design - to keep Tidy Chat "dumb enough" that anyone can maintain it in my absence and so that it should never break between patches or game updates. There are some downsides to this approach but I consider it a worthwhile tradeoff.

## What Tidy Chat _Won't Do_

- Block messages from other plugins. If you wish to toggle a particularly annoying or spammy plugin message off then please contact the developer in charge of the plugin and request they add a setting to toggle the message(s) off.
- Block any messages from the Announcement channel or any of the Game Master channels.
- Block arbitrary messages sent from other players or messages containing specific keywords. Use No Soliciting for such functionality. (Chat History is a bit of an exception to blocking messages from other players - as only repeated messages are blocked.)


## Settings

Visit one of the following pages to see the filters for that tab explained

- [General](https://github.com/NadyaNayme/TidyChat/wiki/General-Settings)
- [System](https://github.com/NadyaNayme/TidyChat/wiki/System-Filters)
- [Emote](https://github.com/NadyaNayme/TidyChat/wiki/Emote-Filters)
- [Loot & Obtain](https://github.com/NadyaNayme/TidyChat/wiki/Loot-&-Obtain-Filters)
- [Loot](https://github.com/NadyaNayme/TidyChat/wiki/Loot-Filters)
- [Progress](https://github.com/NadyaNayme/TidyChat/wiki/Progress-Filters)
- [Crafting & Gathering](https://github.com/NadyaNayme/TidyChat/wiki/Crafting-Filters)
- [Whitelist](https://github.com/NadyaNayme/TidyChat/wiki/Whitelist)

## Localization

Tidy Chat is designed to work with each the Client's chat languages: Japanese, English, German, and French. While most filters have been localized to work for each language - 100% coverage has not been reached for every language. In addition, the in-game settings have yet to be translated. If you would like to help with the localization process and are fluent in Japanese, German, or French you can help by provididing translations on [Crowdin](https://crowdin.com/project/tidy-chat).

## Crashes?

Tidy Chat doesn't really do anything that should ever result in a crash - since I avoid touching game data as much as possible. However... I've had two (2) reports where it was crashing and reinstalling Tidy Chat resolved the issue permanently. These crashes are almost certainly related to a corrupted configuration file - and the source of the corruption is not yet known. If you encounter any crashes where Tidy Chat is to blame please reinstall or delete your configuration file to generate a fresh one. I'm sorry for the inconvenience. If generating a new configuration file does not resolve the problem - please open an issue on this Github or contact me directly on Discord (@Nyu#0117).