## Contents

1. [Voice Auto Scaler](https://github.com/ClanBadJas/ClanBotJas/wiki/Functions#voice-auto-scaler)
2. [Voice Auto Rename](https://github.com/ClanBadJas/ClanBotJas/wiki/Functions#voice-auto-rename)
3. [Role Bot Channel Settings (self-role)](https://github.com/ClanBadJas/ClanBotJas/wiki/Functions#role-bot-channel-settings-self-role)
4. [Auto Role](https://github.com/ClanBadJas/ClanBotJas/wiki/Functions#auto-role)
5. [New Purge After option](https://github.com/ClanBadJas/ClanBotJas/wiki/Functions#new-purge-after-option)
6. [Generic commands](https://github.com/ClanBadJas/ClanBotJas/wiki/Functions#generic-commands)


## Voice Auto Scaler
![AutoScaler](https://github.com/ClanBadJas/ClanBotJas/blob/master/docs/screenshots/AutoScaler.png)

The Voice Auto Scaler functionality of this bot keeps an eye on a specific Voice Channel Category in the Discord server and makes sure there is always an empty Voice Channel available to use. When a user joins an empty Voice Channel, the bot creates a new Voice Channel to be available for other users that want their own Voice Channel. When users leave a Voice Channel, the extra Voice Channel will be removed automatically, to eventually get back to a single empty Voice Channel. The AutoScaler functionality works on a clone Voice Channel basis, if the server is boosted and has access to higher quality bitrates make sure the first Voice Channel is configured to use the premium settings, all Voice Channels created by the Voice Auto Scaler will use these settings.

The Voice Auto Scaler can be configured with the following .env variables:
```env
# Voice Auto Scaler settings
# Enable or Disable Voice Auto Scaler, true/false
VOICE_SCALER_ENABLE = true
# ID of the category to auto scale voice channels in
VOICE_CHANNEL_CATEGORY = 886364798749848896
# Default name for auto scaling voice channels
VOICE_CHANNEL_DEFAULT_NAME = 'Voice Channel'
```

## Voice Auto Rename
![AutoRename](https://github.com/ClanBadJas/ClanBotJas/blob/master/docs/screenshots/AutoRename.png)

On top of the above Voice Auto Scaler functionality, the bot is also built to reflect the activity which has the majority amongst the users in the Voice Channel. For example, if three users are in a Voice Channel and two of them are playing the game Factorio, the channel name will change to "Factorio". In a 50-50 situation, a random user activity will be selected. When all users disconnect, the Voice Channel name will automatically be reset to the default name specified in the `.env` with the `VOICE_CHANNEL_DEFAULT_NAME` variable.

## Role Bot Channel Settings (self-role)
![RoleBot](https://github.com/ClanBadJas/ClanBotJas/blob/master/docs/screenshots/RoleBot.png)

Our community has created a fairly extensive list of Text Channels with specific subjects. To avoid clutter and allow users to see only what they want to see, the Text Channel subscription service has been created. Users can visit a designated Text Channel to see all available Text Channels to enable/disable for themselves. This is all done with Buttons that toggle roles on the user, a simple click or tap on the Buttons will configure the user's view in the Discord Client.

To ease on management tasks, ClanBotJas can create new Text Channels, corresponding roles and permissions with a single command. The configuration can be edited and updated on the fly through Slash Commands. Any changes in configuration, Roles and Text Channels are written to disk for persistency. After a restart, all existing Buttons will be activated and functional again.

On start, Role Bot will walk through the configuration and will create all Text Channels and Roles in the server if they don't already exist. This can help during the initial setup, create the config file (`data/menu.json`) with all required Text Channels and Roles before starting the bot. Existing entries will not be adjusted and are skipped to avoid destruction to the Discord server.

The Role Bot can be configured using the following .env variables:
```env
# Self-Role text channel subscription settings
# Enable or Disable Self-Role channel subscriptions, true/false
ROLEBOT_ENABLE = true
# ID of the text channel where subscription options should appear
ROLEBOT_SETTINGS_CHANNEL = 885965370068838858
```

## Auto Role
![AutoRole](https://github.com/ClanBadJas/ClanBotJas/blob/master/docs/screenshots/AutoRole.png)

The Auto Role functionality is fairly simple. Whenever a new member joins the Discord server, the bot will add a pre-configured role or set of roles to the user. This allows for more granular behaviour in combination with the Role Bot, for example, assigning default Text Channel roles which can be de-activated through the Role Bot later on if the user wishes to do so. Obviously, there are a lot more use-cases, like giving everyone the moderator role just because you can! (Not recommended...)

The Auto Role can be configured using the following .env variables:
```env
# Auto-Role settings
# Enable or Disable Auto-Role, true/false
AUTO_ROLE_ENABLE = true
# Roles to instantly add to new members joining the server, comma separated
AUTO_ROLES = Enrolled,Fun,tf2
```

## Polls
![Poll](https://github.com/ClanBadJas/ClanBotJas/blob/master/docs/screenshots/Poll.png)

ClanBotJas has the ability to set up Polls using the interative drop-down menu's and generate a fancy image showing the results when the poll is closed. A tally is kept current in an embed to see the vote count. As soon as the poll closes, the embed is frozen and shows the final counts. Up to 10 voting options can be set and the polls can be configured in "Percentage" or "Cumulative" mode. In "Percentage" mode, all options together add up to 100%, used for gauging interest and finding a single best option/winner. "Cumulative" mode gathers interest per option and shows what percent of users chose that option, usually people are allowed to choose multiple options and the outcome can have multiple winners.

The Poll settings can be configured using the following .env variables:
```env
# Poll settings
# Enable or Disable Polls, true/false
POLL_ENABLE = false
# We have supplied the Helvetica font, please provide your own in the data folder if you wish. (TrueType/.ttf only!)
# Font Regular (default = Helvetica.ttf)
POLL_FONT_REGULAR = Helvetica.ttf
# Font Bold (default = Helvetica-Bold-Font.ttf)
POLL_FONT_BOLD = Helvetica-Bold-Font.ttf
# If fonts other than the default are used, scaling might be required. (default = 10)
POLL_FONT_SCALE = 10
```

## New Purge After option
![PurgeAfter](https://github.com/ClanBadJas/ClanBotJas/blob/master/docs/screenshots/PurgeAfter.png)

Everybody probably knows the `purge <#>` command used in pretty much every bot up until today. Fewer people know about the horrendous limitations of this command, like a maximum of 99 messages and messages cannot be older than 14 days. There was no way to effectively purge what you actually wanted to clean up. We still provide this functionality through the Slash-command but we've also added a new way.

ClanBotJas has implemented a new approach to this functionality. The bot hooks into the context-menu of the Discord Client and shows the "Purge from" command when you right click a message and then go to "Apps". Regardless of age or the number of messages, every message **after** the selected message will be purged by the bot.

## Generic commands
ClanBotJas has a few generic commands to use:
- !say - Will remove the message of the user and send the message as the Bot. (Will be upgraded to /say soon!)
- /getid - Will print the UserID of the requester.
- /ping - Shows Discord and API latency.