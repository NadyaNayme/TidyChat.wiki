# Frequently Asked Questions

## Q: Why does Tidy Chat block ______ message?

Because a filter hasn't been written for it yet. For most channels - Tidy Chat works by blocking all messages because each channel has thousands and thousands of possible messages. Writing filters to filter out every possible message is a fool's errand. It makes more sense to work in reverse: block everything and whitelist messages players actually care about.

## Q: Why are some useful settings and filters not enabled by default?

I try to take into consideration that players may use Tidy Chat without using other plugins. For example, using `RepairMe` means players don't really need the `Spiritbond complete` messages but not everyone will have `RepairMe` installed or want to use it! So the message is shown by default but can be hidden so that players who instead use `RepairMe` can filter the spiritbond message from chat.

Similarly - some Better Messaging settings must be enabled to prevent user confusion. It wouldn't be expected by users that a chat filtering plugin would copy anything to your clipboard - so the setting to copy `/say` messages must be enabled by the user first.

Because of this - it is highly recommended that you spend some time quickly going over Tidy Chat's settings after your first install. There are many settings you may wish to disable and many more you might wish to enable!

## Q: Does Tidy Chat work with Chat2?

Yes. Chat2 concerns itself with how your chat functions - and at the end of the day has to mimic vanilla functionality. Tidy Chat concerns itself with what messages reach your chat log. There should never be any conflicts between the two.