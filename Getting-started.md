
# Getting Started
## Setup
- Before starting set up a Discord bot Account (You can follow [these](https://github.com/bjm021/momobot/wiki/Obtaining-a-token---Invite-bot-to-server) instructions)
- Download the compiled binary file from the [latest release](https://github.com/bjm021/momobot/releases/latest)
- Run the Jar vile for the first time using `java -jar momobot.jar`
	- This will create a sample config file throw an error because no bot token is set
- Edit the `config.json` file and add the Bot Token of your Bot account
- Add your user id under the admin section
	- expand the `[]` and add your id within `"`
		- example `admins : [ "your_id" ]`
	- You can add other admins later by using `-addadmin <id>` command
- Start the bot one more time with `java -jar momobot.jar` and it should work fine

## Commands
To learn more about the command use the `-help` command
A Wiki page will be added later

## Common Issues
Comming soon