# Configuration

Now's where the real stuff begins. As of right now, the bot **will not** run on your server. This is due to some hardcoded values that must be edited. Here's a detailed rundown of exactly what you need to edit.

> **IMPORTANT** You will need to ensure **Developer Mode** is on in your user settings. This ensures that you are able to copy IDs of channels, roles, etc. Instructions on how to find IDs can be found [here](https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-).

> * [Discord Bot Token](#discord-bot-token)
> * [Twitter Webhooks](#twitter-webhooks)
> * [Raid Settings](#raid-settings)
> * [Settings](#settings)
> * [Filters](#filters)
> * [Reputation Settings](#reputation-settings)
> * [Ban Appeal Link](#ban-appeal-link)
> * [User DB](#user-db)
> * [Bot Permissions](#bot-permissions)

[This](https://github.com/Nookbot/Nookbot/blob/master/config.js.example) is the current `config.js.example` file and has all that we need for the configuration of the bot. Rename this file to `config.js`.

## Discord Bot Token

The token of a bot is basically the identity it has in order to communicate with the Discord API. This token is extremely important and must be kept **HIDDEN FROM EVERYONE**!!!

> **IT'S VERY IMPORTANT THAT YOUR TOKEN STAYS HIDDEN, OTHERWISE ANYONE COULD ACCESS YOUR BOT AND YOUR SERVER!!!**

To obtain your bot's token, head to the [Discord Developers Applications Page](https://discordapp.com/developers/applications), and click on your application. Then click **Bot** in the sidebar and click **Click to Reveal Token** and copy that long string of seemingly random letters and numbers.

Paste that string inside the quotes in the token property at the top of the `config.js` file. 

    const token = '';

## Twitter Webhooks

You may or may not use the Twitter webhooks we use. They're not required for the core functionalities of Nookbot but if you're willing to experiment with the [twitter-lite NPM package](https://www.npmjs.com/package/twitter-lite) and acquire a Twitter API key, you're more than welcome to.

    // Twitter
    twitterAPIKey: '',
    twitterAPISecret: '',
    twitterAccessToken: '',
    twitterAccessTokenSecret: '',
    followedTwitterUsers: [],
    
    // Webhooks
    twitterHookID: '',
    twitterHookToken: '',

## Raid Settings

These are the settings used to calculate when *Raid Mode* is activated. *Raid Mode* locks all channels if these criteria are met and produces a list of all members involved in a raid and prompts any moderator if they would like to ban them all.

    // Raid Settings
    raidJoinsPerSecond: 10,
    raidJoinCount: 10,

## Primary Settings

These are the primary settings used for Nookbot.

> ALL IDs SHOULD BE **STRINGS**, NOT INTEGERS!

    // Settings
    prefix: '.',                     // Any sequence of characters
    verifiedRole: 'role ID',         // Verified role (optional)
    reddRole: 'role ID',             // Redd role (optional)
    headReddRole: 'role ID',         // Head Redd role (optional)
    modRole: 'role ID',              // Mod role (optional)
    headModRole: 'role ID',          // Head Mod role (optional)
    adminRole: 'role ID',            // Admin role (optional)
    staffChat: 'channel ID',         // Main staff chat
    modMail: 'channel ID',           // Modmail channel
    reportMail: 'channel ID',        // Report channel (optional)
    actionLog: 'channel ID',         // Main log channel
    joinLeaveLog: 'channel ID',      // Join/leave channel
    modLog: 'channel ID',            // Mod log channel
    musicText: 'channel ID',         // Music text channel (optional)
    music: 'channel ID',             // Music voice channel (optional)
    sesReqText: 'channel ID',        // Session request channel (optional)
    sesCategory: 'channel ID',       // Session category (optional)
    calendar: 'channel ID',          // Calendar channel (optional)

## Filters

These are basically the auto moderative filters used on the server. They're pretty self-explanatory I believe.

    // Image-Only channels
    imageOnlyChannels: ['channelID'],
    
    // Newline Limit Settings
    newlineLimitChannels: ['channelID'],
    newlineLimit: 10,
    imageLinkLimit: 3,

    // No-Mention channels
    noMentionChannels: ['channelID'],

## Reputation Settings

These are the properties used to alert the staff of reputation thresholds reached.

> **NOTE:** Since the reputation system has been disabled permanently on the ACNH server, the code pertaining to these properties has been removed.

    // Reputation Settings
    negativeRepLimit: 20,
    positiveRepLimit: 20,

## Ban Appeal Link

The link to the ban appeal. Completely optional.

    banAppealLink: 'LINK',

## User DB

These are the settings pushed in the userDB Enmap.

> **DO NOT CHANGE ANYTHING! MAJOR FEATURES OF THE BOT RELY ON THIS!**

    // UserDB
    userDBDefaults: {
      friendcode: '',
      island: {
        islandName: '',
        fruit: '',
        characterName: '',
        hemisphere: '',
        profileName: '',
      },
      positiveRep: 0,
      negativeRep: 0,
      posRepList: [],
      negRepList: [],
      roles: [],
      nicknames: [],
      usernames: [],
      infractions: [],
      lastMessageTimestamp: 0,
    },

## Bot Permissions

The properties below dictate who can run some high-level commands that are potentially dangerous to the bot such as `eval`.

    // Bot Perms and Stuff
    ownerID: 'userID',                 // Owner of the bot.

    admins: ['userID', 'userID'],      // Admins of the bot, no of your server (optional)

    ignoreMember: ['userID'],          // Members to ingore for moderative actions such as logs (optional)

    ignoreChannel: ['channelID'],      // Channels to ignore for moderative actions such as logs (optional)

    support: ['userID', 'userID'],     // Support members of the bot (optional)

> **DO NOT CHANGE ANYTHING WITH THE `permLevels` ARRAY!**

Alright, it seems you've completed the configuration of your very own process of Nookbot! Congrats!


<div align="left"><a href="https://github.com/Nookbot/Nookbot/wiki/Initial-Software-Setup">← Initial Software Setup</a></div><div align="right"><a href="https://github.com/Nookbot/Nookbot/wiki/Final-Touches">Final Touches →</a></div>