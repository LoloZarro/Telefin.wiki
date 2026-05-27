All configurable options include a short description directly in the configuration UI.

## General

### Server URL

Media notifications (such as **Item Added**) include media images by default.  
To fetch these images, **Telefin** requires the Jellyfin server URL.

You may use either:
- an internal URL (for example, an IP address)
- an external/public URL.

If no URL scheme is provided, `http` will be used by default.

### Metadata wait multiplier

This value will configure the number of runs (scheduled task: "Library changed notifier") Telefin will wait for metadata to become available, before dropping the items from the queue. When an item is added to the library, Jellyfin will usually start populating the metadata. The time it takes for this process can vary for various reason from server to server.

Telefin will not process added items unless metadata is present, as the configurable placeholders depend on it. Using this value and the interval of the scheduled task, users can configure the total time before items from the queue are dropped.

The minimal value is 1, while the maximal value is 100.

> [!NOTE]
> Telefin groups items that belong together to reduce the number of notifications, e.g. a season with 10 episodes will produce 1 Notification for the season. If the server fails to populate metadata for the season all items belonging to it will be dropped as well.

### Playback start debounce (milliseconds)

This value configures the timespan where Telefin will only notify the first time about playback for the same item on a per-user basis. 

Jellyfin will emit multiple events for various reason (example: playback error on first try) in rapid succession. Depending on server configuration this can happen constantly or only rarely. 

The minimal value is 0, meaning disabled, while the maximal value is 60'000 (60s).

### Suppress notifications for moved media

When media is moved between folders Jellyfin will emit a deleted and added event for it, which will then cause Telefin to send out notifications if configured. Jellyfin does not have a native 'moved item' event and does not offer a way to configure this behaviour.

If this option is enabled, Telefin will try to detect library moves and supress the notifications for those items. The detection is based on heuristics, which is inacurate by nature and can cause false-positives as well as false-negatives.

> [!WARNING]
>In order for the detection to work, Telefin has to hold all received added/deleted items in memory until no new events are received and all items in the queue have their metadata populated. This will most likely increase the time until notifications are sent out. If there server is slow to populate metadata, it's probably also best to increase the interval of the 'Library changed notifier' task or the 'Metadata wait multiplier', else items could be dropped from the queue will metadata is still populating and mess up detection.

### Mintenance Messages

This is where you can define custom messages, which can be sent out by using the according Tasks _(Dashboard → Scheduled Tasks → Telefin)_ to notify users about planned maintenance. The tasks will send the according notification to all configured chats of each user that is enabled.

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

