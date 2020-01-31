## Description

The Bot's character functionality allows users to save their Final Fantasy XIV character information and display it using the commands !iam and !whoami respectively. Users can also view other users characters using the !whois command. The use of these commands is restricted to whichever channel !setTarget has been used in (See bot utility functions).

## Details

The bot retrieves character information by making calls to the [XIV API](https://xivapi.com/) . These calls return information in JSON format. When the !iam command is used, only the information necessary to retrieve the character data is stored. Upon successful retrieval a message is displayed to the user.

![Character save success](https://i.imgur.com/6zjSrnO.png)

When the user later uses the !whoami or !whois commands, the bot uses the data it stored previously to retrieve the character data from the XIV API and generate a embed based on that information.

![Character Embed Example](https://i.imgur.com/ekx7fmk.png)

On average, it takes 4-6 seconds for the bot to retrieve and display character data. For this reason, while the bot is retrieving data the typing status is used to prevent the user from becoming impatient and repeating the command.
