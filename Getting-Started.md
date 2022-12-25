## Download code

Here you have two options. If you like working with [Git](https://git-scm.com/), you can go below to [Using Git](#using-git). If you would instead like to download the code as a .zip without any version control, you can skip to [Downloading a Zip](#download-a-zip).

### Using Git

> NOTE: I assume you know the basics of Git, so this section is mainly about how to fork the template to your repo, not an in-depth tutorial on Git.

If you want to use Git with this project, start by creating a fork of this template. Head to the main page, click the "Use this template" button, then click "Create a new repository"

<img width="214" alt="image" src="https://user-images.githubusercontent.com/29359616/209474833-8b68771b-d8b4-44f3-9749-55d5944d42cf.png">

Give your new repository a name, and click "Create repository from template"

<img width="500" alt="image" src="https://user-images.githubusercontent.com/29359616/209474859-e0f82a29-eafb-4298-9a40-4cde26605a1e.png">

Now go to your newly created repo and click the code button.

<img width="350" alt="image" src="https://user-images.githubusercontent.com/29359616/209474900-fb86f945-ff05-4c15-b638-1bdd983b079e.png">

Copy the HTTPS link and then you can use it however you would like. You can use the git CLI to [clone the repo](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository) (Scroll down to the cloning section) and make commits in VSCode or use an app like [Git Tower](https://www.git-tower.com/) to do it all for you.

### Download a Zip

<img width="375" alt="image" src="https://user-images.githubusercontent.com/29359616/209475526-5c973ece-8994-4e5c-9da2-ade63c79cee3.png">

To just download a .zip, go to the main page of this template and hit the code button. Click on the "Download Zip" button. Save this zip file to a Documents or Project folder you have. Unzip it with something like [7 Zip](https://www.7-zip.org/) (Win) or double-click it on mac. Now you should have the code ready!

## Setting up your .env

In order to run your bot, you need to provide the code with some information about your bot. This information is stored in the `.env` file. Find the file called `.env.example` and rename it to `.env`. This file has all the values you need to fill in.

```js
TOKEN=      // Your discord bot token. Don't send this to anyone or they could access your bot.
CLIENT_ID=  // The client ID of the bot.
GUILD_ID=   // The guild ID of the server you're testing commands in.
```

To fill in the `GUILD_ID`, you must have [developer mode](https://www.howtogeek.com/714348/how-to-enable-or-disable-developer-mode-on-discord/) enabled. Create or find a server (called a guild in coding lingo 😉) that you own for testing. Right-click on the server in the sidebar and click on copy ID

<img width="180" alt="image" src="https://user-images.githubusercontent.com/29359616/209478184-677f50cd-6e78-4490-839d-3a9cd73f353c.png">

Paste this in after `GUILD_ID=`. Make sure there aren't any spaces in the file. To fill in the other two values, read the next part about creating a bot.

## Creating a Bot

To create a discord bot for your code, head to the [Discord developer portal](https://discord.com/developers/applications), sign in, and click  "New Application". Give your application a name, agree to the TOS, and click "Create". You will then be greeted with this screen.

<img width="1080" alt="image" src="https://user-images.githubusercontent.com/29359616/209478020-48778463-ed31-4220-873a-ba0c03e90d6a.png">

In order to create an actual bot, click on "Bot" in the sidebar, then click on "Create Bot". In order to advance to the next step, you need 3 things.

### Getting your Bot Token

To get your bot token, stay on the "Bot" page and click on "Reset Token" and grab the new token. Note that once you close the page, you cannot get the token back unless you regenerate a new one.

<img width="761" alt="image" src="https://user-images.githubusercontent.com/29359616/209478089-659194d9-dc2b-4242-a315-0b7286bbb27e.png">

Copy this value and paste it after `TOKEN=` in the `.env`, again without spaces.

### Getting your Client ID.

To find your client ID, go to the General tab of the OAuth page and copy the "Client ID" value.

<img width="607" alt="image" src="https://user-images.githubusercontent.com/29359616/209478393-ee417428-442d-424b-b801-7843d8c88039.png">

Paste this after the `CLIENT_ID=` field in the `.env`.

### Creating an Invite Link

In order to actually invite your bot to your testing server, you have to make an invite link. To get to the generator, click on "OAuth", then "URL Generator". For scopes, select only `bot` and `applications.commands`

<img width="920" alt="image" src="https://user-images.githubusercontent.com/29359616/209478576-a9300111-9792-4a30-8339-b7595c44bb69.png">

For permissions, select the permissions that you think your bot needs. I always chose "Administrator" when testing just to avoid issues with missing permissions, but eventually when releasing your bot, figure out what permissions your bot needs to function and select those when sharing your invite link. Once you've selected the scopes and permissions, to actually invite your bot to the server copy the link from the bottom of the page and paste it into a new browser page. Select the testing server you want to invite the bot to (probably the same one you copied the guild id from), click "Continue", and make sure the permissions look good. Then click "Authorize".

## Running your Bot

Make sure you have [NPM](https://www.npmjs.com/) and [Node](https://nodejs.org/en/) installed. Navigate to the folder in a terminal. You can use VSCode's terminal to make this easier. Install necessary packages, like discord.js by running `npm i` in the terminal. Once it's done installing, type `npm start`. If all goes well, your bot should appear online and respond to the example commands!