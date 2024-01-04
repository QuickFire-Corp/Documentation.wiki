# Details

QuickAuth is based on LimboAuth, and is pretty much exactly the same as far as the user is concerned.
The main difference is that QuickAuth is designed to link with Invision Community so the user only needs one set of credentials.

When a user logs into the server for the first time, QuickAuth will check the Invision database for an account with the same username.
If one is found, QuickAuth will create a new account for the user, and link the two together.
The user will then be asked for their password, which will be their Invision password.
If the user has set up 2FA, they will also be asked for their 2FA code. After providing that, they will be logged in and able to play.

If the plugin can't find an account with the same username, it will ask the user to register, like LimboAuth normally does when a new user connects.
The user will be asked to set a password, and when provided, QuickAuth will create a new account for the user in Invision, and link the two together.
The user won't have an email address set, but they can set one by logging into the Invision site with their username and password.

Because Invision accounts are designed to be more permanent than the cracked Minecraft users LimboAuth was designed for, the commands that remove registered accounts have been disabled.
If you want to remove an account, you'll need to do it through the Invision admin panel.
