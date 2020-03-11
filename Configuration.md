# Configuration

Now's where the real stuff begins. As of right now, the bot **will not** run on your server. This is due to some hard coded values that must be edited. Here's a detailed run down of exactly what you need to edit.

> **IMPORTANT** You will need to ensure **Developer Mode** is on in your user settings. This ensures that you are able to copy IDs of channels, roles, etc. Instructions on how to find IDs can be found [here](https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-).

> * [Discord Bot Token](#discord-bot-token)
> * [Default Settings](#default-settings)
> * [Owner, Admins, and Support Team](#owners-admins-and-support-team)

[This](https://github.com/Nookbot/Nookbot/blob/Development/config.js.example) is the current `config.js.example` file and has all that we need for the configuration of the bot. Rename the this file to `config.js`.

## Discord Bot Token

The token of a bot is basically the identity it has in order to communicate with the Discord API. This token is extremely important and must be kept **HIDDEN FROM EVERYONE**!!!

> **IT'S VERY IMPORTANT THAT YOUR TOKEN STAYS HIDDEN, OTHERWISE ANYONE COULD ACCESS YOUR BOT AND YOUR SERVER!!!**

To obtain your bot's token, head to the [Discord Developers Applications Page](https://discordapp.com/developers/applications) and click on your application. Then click **Bot** in the sidebar and click **Click to Reveal Token** and copy that long string of seemingly random letters and numbers.

Paste that string inside the quotes in the token property at the top of the `config.js` file.

## Default Settings

Next we'll look at the Default Settings object and configure that for you server. Most of it is pretty self-explanatory but we'll run through it anyways.

Scroll down to the `defaultSettings` object and ensure the following properties are correct for your server.

> **ALL** of the below properties are **STRINGS**, not integers.

> * `prefix` - Replace with the prefix you wish to use. Can be any string of characters.
> * `verifiedRole` - Replace with the role name that verified members receive.
> * `modRole` - Replace with the role name of the moderator role.
> * `adminRole` - Replace with the role name of the administrator role.
> * `staffChat` - Replace with the channel ID of the main staff channel.
> * `actionLog` - Replace with the channel ID of the main log channel.
> * `modLog` - Replace with the channel ID of the mod log channel.
> * `musicText` - Replace with the channel ID of the music text channel.
> * `music` - Replace with the channel ID of the music voice channel.

## Owner, Admins, and Support Team

Next we'll be taking a look at the `owner`, `admins`, and `support` properties. These dictate which users on your server can run certain, high-level commands, such as `eval` or `reboot`.

Scroll down to the `owner` property of the `config.js` file.

> Note: `admins` and `support` members are completely optional. You can choose whether or not to edit them. The `owner` property on the other hand is **required**.

> * `owner` - Replace with the user ID of the owner of the bot (probably you).
> * `admins` - Insert the user IDs of the admins of the bot. You can add more if you wish.
> * `support` - Insert the user IDs of support members of the bot. you can add more if you wish.

Alright, it seems you've completed configuration of your very own process of Nookbot! Congrats!