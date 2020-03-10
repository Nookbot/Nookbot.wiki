# Initial Software Setup

Now’s where the real meat of everything is. There’s a lot of information here so we’ve split it up into a few parts:

* [Git](##git)
  * [Windows](###windows)
  * [Linux](###linux)
  * [Mac OS X](###mac-os-x)
* [Node.js](##nodejs)
  * [Windows](###windowsmac-os-x)
  * [Linux](###linux-1)
* [Cloning the Bot](##cloning-the—bot)
* [Dependencies](##dependencies)

Each section is integral in getting Nookbot up and running in your server, so make sure to read through everything!

## Git

I’m sure you’ve heard of **Git**. Hell, you’re currently on a repository site for Git repos, but you might not have Git installed.

> If you already have Git and the Git Bash shell, you can skip this section.

### Windows

Head to the [Git Downloads Page](https://git-scm.com/downloads) and choose the Windows download.

Run through the installer and you can pretty much keep all the defaults and bam, you should now have Git and the Git Bash shell installed.

### Linux

If you’re on Linux, you probably know how to use the command line so to install Git, simply run the following command, adjusting for your package manager of course:
```
$ sudo apt-get install git
```

### Mac OS X
Wow, what luck! Git comes pre installed with most modern versions of Mac OS X! If you are unsure if Git is installed though, run the following command:
```
$ git --version
```

If you have Git, you can skip to the next step. If not, scroll back up to the Windows section of Git installation and follow those instructions for Mac OS X because lord knows I’m not retyping that and they’re pretty similar in terms of installation.


## Node.js

Node.js basically allows JavaScript code to be executed outside of a browser and is essential for any Discord bot using JS.

### Windows/Mac OS X

First, head to the [Node.js Downloads Page](https://nodejs.org/en/download/) and download the the LTS version (currently v12) for your operating system.

Run the installer and follow the on screen prompts.

Once finished, open the **Command Prompt** (Windows) or **Terminal** (Mac OS X) and run the following command to confirm successful installation:
```
$ node -v
```

Congrats! You’ve successfully installed Node.js!

### Linux

Again, if you’re using Linux, it’s assumed you know the command line so we’ll just make this simple for you. To install Node.js and it’s package manager NPM, run the following command:
```
$ sudo apt install nodejs
```

Confirm your installation by running
```
$ node -v
```

Boom, done. Easy? Yeah, obviously, it’s Linux after all.

## Cloning the Bot

Alright, now you actually have to get the bot’s code. This is actually rather simple and the reason you needed to install Git so pay attention.

Open **Git Bash** (or just a normal terminal on **Linux**) and run the following command:
```
$ git clone https://github.com/Nookbot/Nookbot.git
```

This clones the entire repository and allows you to access and run our code locally.

And that’s literally it. You’ve successfully cloned our repository! Now though, you must install the dependencies required for it to actually run.

## Dependencies