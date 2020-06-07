# Creating a Discord Bot Account

Alright, so the first step in creating a Discord bot is to actually create the account. This isn't a normal account though, it's a bot account. So this will walk you through all the steps needed to create your very own Discord bot!

## Creating the Account

Head to the [Discord Developer's Applications Page](https://discordapp.com/developers/applications/me) and click **New Application**. Give your application a name and click **Create**.

Click on the sidebar and click **Bot**. Now click **Add Bot** and confirm.

Now, a very **IMPORTANT STEP!** Be sure to **ENABLE** the **Presence Intent** and the **Server Members Intent**. These ensure your bot has access to important data from the Discord API.

Congratulations! You've successfully created a Discord Bot, but it's useless without a home. Time to find it one!

## Inviting the Bot to Your Server
> Remember that you need to have the *MANAGE_SERVER* permission in order to invite bots!

In order to invite your bot to your server, you have to generate an OAuth2 link. This can be done by going to your application's page and clicking on **OAuth2** in the sidebar. Scroll down to **Scopes** and click the **bot** scope. This then generates a link to invite your bot to your server, with generic permissions of course. To edit which permissions are allowed to the bot on join, just scroll down and check the permissions you'd like.

Now copy the link into your address bar and authorize the invite and boom, your bot is now in your server! Of course, it's offline and currently does absolutely nothing but we'll fix that real soon!


<div align="left"><a href="https://github.com/Nookbot/Nookbot/wiki/Home">← Home</a></div><div align="right"><a href="https://github.com/Nookbot/Nookbot/wiki/Hosting">Hosting →</a></div>