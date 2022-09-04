## /createpoll
`/createpoll` `description[txt]` `max_values[1-10]` `percentage_mode[cumulative/respondent]` `option0-9[txt]`

Example, each slash-command option shows as [option: input]:
```
/createpoll [description: Select your favorite fruit] [max_values: 1] [percentage_mode: cumulative] [option0: Apple] [option1: Pear]
```
Will create a poll asking users to select their favorite fruit, the users can select a single answer, either Apple or Pear. The results will be calculated to show a single winning option.

Example 2:
```
/createpoll [description: Which dates are you available?] [max_values:4] [percentage_mode: respondent] [option0: June 1st] [option1: June 2nd] [option2: June 3rd] [option3: June 4th]
```
Will create a poll asking users to select the dates on which they are available, the user can select all 4 answers June 1st - June 4th. The results will be calculated based on how many users select a specific option, multiple options can be the winner.

## /getid
`/getid`

Returns the ID of the user sending the command (Ephemeral message, only the user can see the reply)

## /load
`/load` `cog:[commands/voicechannelbot/rolebot/pollbot/autorole]`

Loads a cog using the cogmanager. Will only list cogs enabled in the .env config. This will effectively start mentioned cog's functionality.

## /ping
`/ping`

Sends a ping request to the bot. Bot will sned a message to the channel stating both the Discord and API latency.

## /purge
`/purge` `amount:[1-99]`

Deletes a number of messages in the channel when invoked. Maximum is 99 and messages may not be older than 14 days. Consider using the context menu within Discord (right-click a message), go to `Apps` and select `purge after` to delete every message **_after_** the selected message.

## /reload
`/reload` `cog:[commands/voicechannelbot/rolebot/pollbot/autorole]`

Reloads a cog using the cogmanager. Will only list cogs enabled in the .env config. This will effectively stop and then start mentioned cog's functionality.

## /rolebot add
`/rolebot add` `category_name:[txt]` `channel_name:[txt]` `role_name:[txt]`

Stages the new category, channel and role in the RoleBot config. If the category, channel or role already exist the creation in Discord will be skipped and the button will be added to the settings channel on cog load. Please use `/rolebot show` to verify your change and `/reload [cog:rolebot]` to commit the changes. Please note that categories are case-sensitive, channels are only allowed to have lower-case no spaces and roles are case-sensitive.

Example:
```
/rolebot add [category_name: Games] [channel_name: rocket-league] [role_name: Rocket-League]
```
Will stage a Text Channel called rocket-league in the category Games and will stage to create and assign the role Rocket-League to the permissions list.

## /rolebot delete
`/rolebot delete` `channel:[txt]`

Will stage a removal of the Text Channel from the settings channel. Does not delete actual Text Channels and Roles for safety. Use `/reload [cog:rolebot]` to commit the changes.

## /rolebot show
`/rolebot show`

Prints the configuration currently written in menu.json in yaml format. If you have staged changes, this is your last check before committing with `/reload [cog:rolebot]`. Keep in mind that a bot restart will also pick up the staged config. Note: The maximum message character count of Discord is 2000, if your config is bigger this command will fail."

## /unload
`/unload` `cog:[commands/voicechannelbot/rolebot/pollbot/autorole]`

Unloads a cog using the cogmanager. Will only list cogs enabled in the .env config. This will effectively stop mentioned cog's functionality.