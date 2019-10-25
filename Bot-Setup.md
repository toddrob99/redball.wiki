### Bot Types
There are three built-in bot types:
* MLB Game Threads - bots can be configured to post and update discussion threads on Reddit related to a specific MLB team
* MLB Data - bots will reply with requested MLB data when invoked via Reddit comment
* Placeholder - bots will just loop without actually doing anything. This is intended to serve as a template for custom bot types

Additional bot types can be defined on the System Config page, in the Bot Types section. Enter a description and module name (e.g. if your module is myCoolBot.py, module name would be myCoolBot)

To set up a custom bot type, place your Python module in the /bots folder and add a custom bot with the module filename (without .py) in the module name field.

### Reddit Authorizations
Reddit API access is managed through redball, rather than each bot having to handle it independently. This allows you to authorize your bot account once and use that authorization for each bot.

To set up a Reddit authorization, first you have to create an app on the Reddit developer website. 

* Log in to Reddit with the account you want your bot to run as
* Go to https://www.reddit.com/prefs/apps
* Click the link/button to create an app
* Give your app a name, redball for example
* Select web app, enter a description and about url if you want
* For redirect uri, it is very important that you enter the same value as the HTTP Root on the System Config page, suffixed with /authorize. This should be the URL you use to access the web interface, e.g. http://localhost:8080/authorize, or if you use a reverse proxy it might be something like https://redball.mydomain.com/authorize. If the redirect uri on your Reddit app does not match the HTTP Root setting plus /authorize, you will receive an `invalid grant` error when attempting to complete the authorization.
* Submit the form to create your app

Once your app is created, you will need to copy the client id and secret into a new Reddit Authorization in the redball System Config page. 

The client id is under your app's name at the top left of the app display. 

Click the edit link on your app to see the secret. 

Select the scopes required for your bot, or just select all of them if you don't know which are required. You can always come back to this page, edit the auth to change which scopes are allowed, and re-authorize if you miss one.

* `edit`: 'Edit and delete my comments and submissions.
* `identity`: Access my reddit username and signup date.
* `modconfig`: Manage the configuration, sidebar, and CSS of subreddits I moderate.
* `modflair`: Manage and assign flair in subreddits I moderate.
* `modlog`: Access the moderation log in subreddits I moderate.
* `modposts`: Approve, remove, mark nsfw, and distinguish content in subreddits I moderate.
* `mysubreddits`: Access the list of subreddits I moderate, contribute to, and subscribe to.
* `privatemessages`: Access my inbox and send private messages to other users.
* `read`: Access posts, listings and comments through my account.
* `submit`: Submit links and comments from my account.
* `subscribe`: Manage my subreddit subscriptions.
* `vote`: Submit and change my votes on comments and submissions.

After you save the Reddit Auth in redball System Config, click the authorize button to open Reddit and allow the app access to your account (make sure you're logged in as your bot account).

If your browser does not open automatically (this will happen if you are running redball on a remote server), ensure you are logged in to Reddit as your bot user, and then click the link in the information bar at the top of the screen to open the authorization URL.

After you authorize the app to access your Reddit account, you should be redirected to redball with a code in the address bar of your browser. The code should be processed by redball automatically, and you should see a refresh token listed under the Reddit Auth you just authorized. If you see an error instead, your redirect uri likely did not match. See above and try again.

### Adding Your Bot
Add a bot on the Bots page by entering a name, selecting the bot type, selecting whether or not to enable auto run, selecting a Reddit Auth if applicable, and clicking Create.

### Running Your Bot
If you enable auto run for your bot, it will start automatically when redball starts up. 

If you manually stop a bot, it will remain stopped until you start it or redball is restarted (if auto run is enabled).

If your bot stops unexpectedly due to an error, redball includes an overwatch process that will start it again within seconds.

### Configuring Your Bot
Each bot has its own flexible configuration. You can view and manage a bot's configuration by clicking the bot's Edit button on the Bots page. From here you can edit values of existing keys, and add new keys. If you want to add new keys with options or parent key relationships, or if you want to import settings in bulk, redball has support for uploading a file in json format containing the bot's settings. See the API section (POST and PUT /api/v1/bots/<bot_id>/config) for example format.

The redball platform will pass two parameters to the run() function of the bot module. 

* A bot object, so the bot can monitor for the bot.STOP flag and end its process when instructed to do so.
* A multi-level dict of categories > settings, including the following as well as any settings defined for the bot:
	* `Database`
		* `dbPath` - path where the bot should access the sqlite database
		* `dbFile` - filename of the sqlite database the bot should use
		* `dbTablePrefix` - prefix the bot should use for all tables it creates/uses
	* `Reddit Auth`
		* `reddit_clientId` - client id from the Reddit app associated with the bot's configured Reddit Auth
		* `reddit_clientSecret` - secret from the Reddit app associated with the bot's configured Reddit Auth
		* `reddit_refreshToken` - refresh token associated with the bot's configured Reddit Auth
	* *`Category`*
		* *`Key`* - Any additional settings defined for the bot will be included in the settings dict with the category as the key and that category's settings as a nested dict.