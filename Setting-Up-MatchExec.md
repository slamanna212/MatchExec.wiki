# Getting started
Welcome! You will need to setup an application in Discord and then add a bot to it. After that you need to run the app. That sounds like a lot, but this guide will walk you through the entire process seamlessly. 

# Discord Setup
You will need to setup a Discord application and bot in the Discord Dev Portal. Then you will need to turn on dev mode in Discord to grab some IDs. Lets dive in. 

1. The [Discord.js Wiki](https://discordjs.guide/preparations/setting-up-a-bot-application.html#creating-your-bot) goes over creating your app and bot in detail. Take note of your application ID and Bot Token.
2. Enable developer mode in Discord if not already enabled. [See here.](https://discord.com/developers/docs/activities/building-an-activity#step-0-enable-developer-mode)

## Recommended Channel Setup
Setup the Discord channels you will be using. You can setup channels however you want but if you are looking for a recommendation or good starting point, try the following. 

### Discord Channels

![Discord Channel Listing](https://github.com/slamanna212/MatchExec/blob/main/.github/assets/DiscordScreenshots/qX27I2.png?raw=true)

### Web UI Settings
*We will be setting these later, once we actually install the app.*

![MatchExec Channel Page](https://github.com/slamanna212/MatchExec/blob/main/.github/assets/WebScreenshots/Channels.png?raw=true)

## Bot Assets
If you want a link to a correctly cropped version of the MatchExec logo for discord, [here you go!](https://github.com/slamanna212/MatchExec/blob/main/.github/assets/DiscordLogo.png?raw=true)

---

# Running the app

## Docker (Recomended)

```
docker run -d \
  --name MatchExec \
  -p 3000:3000 \
  -e TZ=UTC \
  -v $(pwd)/app_data:/app/app_data \
  -v $(pwd)/uploads:/app/public/uploads \
  ghcr.io/slamanna212/matchexec:latest
```
There is also a `docker-compose.yml` file in the repo that can be used. 

### Unraid App Store

I have submitted the form to have MatchExec added to Unraid's Community Applications. I should hear more from them in about 48 hours. 

### TrueNAS Version

After Unraid, will do this https://apps.truenas.com/getting-started/contributing-to-apps/

---

# First Time Config
Once you run the app for the first time you will be walked through a setup. When you get to the Discord Settings page, do the following. 

1. Put your Application ID and Bot Token in the MatchExec Discord settings and click Add Bot

![MatchExec Discord Settings](https://github.com/slamanna212/MatchExec/blob/main/.github/assets/WebScreenshots/DiscordSettings.png?raw=true)

2. This will open discord, sign in if needed and add the bot to your server.
3. When done the MatchExec Discord settings will save. 
4. In Discord, rigth click your server's picture in the left menu and click Copy ID. Put this in for Guild ID.
5. If you want to ping a specific role for new match announcements, open the roles list in the discord server settings. Right click the role you want to mention and click Copy ID. Paste it into the box under Announcement Role in MatchExec's Discord settings. 
6. When you are done you should have AT LEAST Application ID, Bot Token, and Guild ID filled in. Announcement Role is optional. 

Continue with the setup, setting channels. If you are following our example, reference the Channels picture from above.

---

# Running from Source
This is not tested, and I will do my best to fix bugs. I have only run Dev from source, not prod. 

 1. Clone the Repo
 2. Install Node24
 3. Install dependencies with `npm install`
 4. Build the app with `npm run build`
 5. Build the processes with `npm run build:processes`
 6. Run database migrations and seeding `npm run migrate`
 7. Start the app with `npm run prod:start`

---

# If You Have Issues
 - **The app is not starting:** When the app first starts, or updates, the database file gets seeded, or filled, with information. If your disk is slow, this could take some time. Check the container's logs to see what it's doing.
 - Join our discord and post your issue in #support. You can get help, and we can improve this documentation and the apop. 