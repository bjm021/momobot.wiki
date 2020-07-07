# Creating a bot account / obtaining token
## Obtaining token
- Visit [http://discord.com/developers/applications](http://discord.com/developers/applications)
- Create a new Application and give it a name
- Click on `Bot` ant `Add Bot`
	- Confirm the creation of the bot account
- (Optional) Give the Bot a name and avatar
- You can get your token by clicking on the `Copy` button under the Token section
	-	If you accidentally give your token to someone else I strongly recommend you to regenerate it since it gives access to the complete bot account and subsequently all servers on which this account is registered.

## Inviting bot to server
- Visit [http://discord.com/developers/applications](http://discord.com/developers/applications)
- Open the page of your Application
- Go to the `OAuth2` section
- Scroll down to the `scopes` section
- Under `scopes` select `bot` and copy the url beneath the scope section
- Under `Bot Permissions` you may select Administrator or any other role that fits your bot
>It is **recommended to use Administrator** (since this is OpenSource you can check the code) and if you don't select Administrator and don't choose the right options the bot **won't work**
- Open the URL in a web browser 
- Select the server on which to invite the bot 
- Confirm the procedure and et voila 
 
> **Note:** You can invite bots to servers in which you are **admin** .