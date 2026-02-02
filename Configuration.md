All configurable options include a short description directly in the configuration UI.

## Server URL

Media notifications (such as **Item Added**) include media images by default.  
To fetch these images, **Telefin** requires the Jellyfin server URL.

You may use either:
- an internal URL (for example, an IP address)
- an external/public URL.

If no URL scheme is provided, `http` will be used by default.

## Per-user Configuration

This section allows you to configure the bot on a per-user basis.

### User

Select the Jellyfin user you want to configure the bot for.

If you want a bot that is **not tied to a specific user**, it is recommended to:
1. Create a new Jellyfin user
2. Disable that user

All configuration options below this setting apply **only** to the selected user.

### Telegram Bot

- **Bot Token**  
  Telefin requires an existing Telegram bot in order to send messages.  
  You can create a bot by talking to [@BotFather](https://telegram.me/BotFather), which will also provide the bot token.

- **Chats**  
  Configure the Telegram chats that will receive notifications.  
  Each user can have **multiple chats**.
  
  - **Chat ID**  
    Provide the ID of the Telegram chat where notifications should be sent.  
    You can use various Telegram bots to retrieve chat IDs.  
    For example, [@ChatIdInfoBot](https://telegram.me/ChatIdInfoBot) will provide your personal user chat ID.
  
  - **Thread ID**  
    Required if you want to send messages to a specific thread within a group or channel.

### Notification Behavior

- **Enable notifications for this user**  
  Enables or disables **all** notifications configured for this user.

- **Send notifications silently**  
  If enabled, notifications will be sent without triggering notification sounds on the receiving device.

- **Ignore this user's own activity**  
  If enabled, the user will not receive notifications triggered by their own actions.

### Notification Events

Configure the message content for each event. The messages support HTML formatting and event specific variables.

A full list of available variables can be found here:  
https://github.com/LoloZarro/Telefin/wiki/Message-Variables

Disabling an event will disable all sub events as well.

#### Notifications for added and deleted items

Please note, that events for newly items added or deleted will be queued and processed periodically (default: 60 seconds) by scheduled tasks! You can find the tasks in the Jellyfin menu "Scheduled Tasks" under "Telefin", where you can also configure the desired triggers.

<img width="821" height="205" alt="Scheduled Tasks" src="https://github.com/user-attachments/assets/0c064f30-8cd9-4ea9-8565-aeb96ad24259" />

