# FAQ

Here are a few **Frequently Asked Questions!** If your question is not answered here, feel free to DM **Phoenix#0408** on the ACNH server!

## Why do I have to host the bot myself? Can't you guys just make it public and publish an invite link?

While that would be nice and a lot less work for us, for security reasons, we can not. Our code may not be perfect and it's entirely possible that a breach in the bot's database could occur. By only allowing the code to be public, and not the bot process itself, we keep the database secure from malicious intent.

Not to mention, much of the bot was coded to be used on one server only. It simply will not function properly if it was on multiple servers.


## There's some random error whenever I try to run the bot!

Don't worry! Most errors upon startup are caused by either an outdated Node.js version or outdated dependencies. Ensure you have at least **Node.js v12** by typing `node -v` in the terminal and all dependencies are updated to the version specified in the `package.json` file! You can check each dependency by typing `npm ls <dependency-name>`.


## Why do the villager commands not work?

You most likely do not have the necessary data from the **villagerDB** in order for the commands to function properly. Simply run this eval command in your server:

> **NOTE:** You have to be of the correct permission level to run an eval command! The default is level 9: Admin!

    .eval 
    const fs = require('fs');

    try {
     const data = fs.readFileSync('src/villagers.txt', 'utf8');
     const fixedData = data.split('\n');

     fixedData.forEach((vil) => {
       client.villagerDB.delete(vil);
       client.villagerDB.set(vil.trim(), { adopters: [] });
     });
    } catch(e) {
     console.error(e);
    }


## Why does the music command not work?

You most likely do not have the necessary data for the **playlist** database. Don't worry though! You can easily fix this by running in your server `.music update`. This command can only be executed by `level 9: Admins` of the bot!

If it's still not working, check to make sure the `music` and `musicText` properties are correct in the `config.js` file!