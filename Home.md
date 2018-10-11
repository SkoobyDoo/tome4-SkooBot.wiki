## What is SkooBot?

SkooBot is an addon for Tales Of Maj'Eyal (ToME) which provides a hotkey that allows the player to hand over control of their player to a bot, which will attempt to play the game for them until it either dies or runs into a situation which it determines requires human assistance.

It began as a fork of Charidan's player-ai, which was itself a port of the game's built in dumb_ai which pilots the player playing in the background of the menu.

## Will SkooBot beat ToME for me?

In its current state, you're lucky if SkooBot clears a single level for you without being interrupted. After that, it waits for the player to navigate to the next level and then activate the bot again.

Ultimately, the goal for SkooBot is to fully automate the process of starting a new character and leveling up to around level 15. That is not to say that the bot will not function beyond that, but that the majority of development will be focused on automating the experience from level 1 to level ~15. Beyond this portion of the game, situations which require foresight to avoid become increasingly common and writing the bot to predict and play around these situations is currently outside of the scope of what is planned.

## What will SkooBot do?

Ultimately, the goal for starting a character with the assistance of SkooBot will look something like the following:
1. You create a character and assign your starting points.
2. You plot out a build map for where points should be spent while leveling up.
3. You set up your initial ability usage so the bot knows how to play with your starting abilities.
4. You activate the bot.
5. The bot will begin playing the game. This includes fighting enemies, resting, exploring, equipping items, spending level-up points according to the build you plotted at the start, completing escorts, accepting quests, checking town shops for useful items to purchase,  etc.
6. The bot will stop playing under a variety of circumstances that the bot has determined warrant your (hopefully) skilled assistance and caution.
7. The bot will also stop when it learns a new ability and prompt you to configure the usage of the ability by the bot.
8. Upon clearing a level, the bot will continue to the next level as determined by a pre-configured level/dungeon route (Optionally configurable)
9. The bot will terminate its execution at a pre-determined (but configurable) character level. By default this level will be approximately level 15, depending on how well the bot performs once these functions are all implemented.

Ideally, once these functions are all implemented and tuned, a sufficiently good character build will require **zero player intervention** outside of configuring ability use to reach the target level.

For those who would rather just have the current implementation of "auto-explore but with auto-combat as well", this function will always be available.