# Configuration Guide

All the configurable options have a quick description in the configuration UI.

## Server URL

Media notifications, such as "Item Added", will include media images by default. To fetch the images, telefin needs the server url. You can use the internal url like the IP or the external url. If you do not provide a url scheme it will default to using 'http'.

## Per-user configuration

This is where you configure the bot on a per-user basis. 

### User

This is were you select the Jellyfin user you want to to configure a bot for. If you want to configure a non user specific bot, it is reccomend to create a new user and disable it.

All configuration option below this option will be specific to this user.

### Telegram bot

#### Bot Token

Telefin need an existing Telegram bot in order to be able to send messages. The Bot can be created by talking to [@BotFather](https://telegram.me/BotFather). This is also were you can get the token from.

#### Chats

This is were you can configure Chats to which notifications will be sent to. Each user can have multiple chats.

##### Chat ID

Provide the ID of the Telegram chat. There are various bots in Telegram that can be used to retrieve the IDs, [@ChatIdInfoBot ](https://telegram.me/ChatIdInfoBot) for example will provide you with your personal user chat ID.

##### Thread ID

The thread ID is need if you need to specify a channel in a group.

### Notification Behaviour

#### Enable notifications for this user

Turns on/off all configured notifications for this user.

#### Send notifications silently

If enabled, notifications will be sent without triggering notifications sound on the receiver device.

#### Ignore this user's own activity

If enabled, the user will not receive the confiured notifications if he is the reason it was triggered.

### Notification Events

This is where you can configure the messages for each event. The messages support HTML formatting and event specific variables, which can be found [here](https://github.com/LoloZarro/Telefin/wiki/Message-Variables).