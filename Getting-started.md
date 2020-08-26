# Getting Started
## Setup
- Before starting set up a Discord bot Account (You can follow [these](https://github.com/bjm021/momobot/wiki/Obtaining-a-token---Invite-bot-to-server) instructions)
- Download the compiled binary file from the [latest release](https://github.com/bjm021/momobot/releases/latest)
> We now have a automatic setup procedure:
### Automatic Setup
- Run the Jar file and enter `y` in the console (the bot will ask you `Do you want to run the setup? (y/n)`
- Now enter your discord bot token and press enter
- For normal use you should disable the debug mode
- Now you can change the prefix of the bot commands (default `-`)
- Now enter your discord user ID to add you as the first admin (other admins can be added later by commands)
- Enter `y` to restrict the suggested commands (**you should really do that**)
### Manual Setup
- Run the Jar file for the first time using `java -jar momobot.jar`
	- This will create a sample config file throw an error because no bot token is set (if you choose to not activate the setup)
- Edit the `config.json` file and add the Bot Token of your Bot account
- Add your user id under the admin section
	- expand the `[]` and add your id within `"`
		- example `admins : [ "your_id" ]`
	- You can add other admins later by using `-addadmin <id>` command
- Start the bot one more time with `java -jar momobot.jar` and it should work fine

## Commands
To learn more about the command use the `-help` command

Alternatively [here](https://bjm021.github.io/momobot/)

## Common Issues
Comming soon