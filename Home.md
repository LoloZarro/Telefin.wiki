<p align="center">
  <img width="768" height="511" alt="GithubBannerTelefin" src="https://github.com/user-attachments/assets/6238e069-c406-4bee-8175-75fd1708e314" />
</p>

## About

**Telefin** is a Jellyfin plugin that enables **Telegram notifications for Jellyfin events**.
It allows Jellyfin administrators to configure **Telegram bots on a per-user basis**, giving each user full control over which events they want to be notified about and how those notifications look.

Every supported Jellyfin event can be individually enabled or disabled, and each event message is fully customizable using a powerful **placeholder system**. This makes Telefin suitable for both simple alerts and highly detailed, personalized notifications.

Telefin is designed to be lightweight, flexible, and easy to configure directly from the Jellyfin admin interface.

## Features

* 📬 **Telegram notifications for Jellyfin events**
* 👤 **Per-user configuration**

  * Each Jellyfin user can configure their own Telegram bot
  * Notifications are isolated per user
* ⚙️ **Event-based notification control**

  * Enable or disable notifications per event
  * Configure which events send messages
* ✏️ **Customizable message templates**

  * Each event has its own configurable message text
  * Supports dynamic placeholders (e.g. media title, user name, playback info, etc.)
* 🧩 **Extensible placeholder system**

  * Use predefined placeholders to build rich notification messages
  * Placeholder reference is maintained separately for clarity
* 🖥️ **Native Jellyfin plugin**

  * Fully integrated into the Jellyfin plugin system
  * No external services required beyond Telegram

## Supported Jellyfin Events

Telefin can send Telegram notifications for the following Jellyfin events.
Each event can be enabled or disabled independently per user and has its own configurable message template.

### Library Events

* `ItemAdded`
  Triggered when a media item is added to the library.
* `ItemDeleted`
  Triggered when a media item is removed from the library.

### Authentication Events

* `AuthenticationSuccess`
  Triggered on successful user authentication.
* `AuthenticationFailure`
  Triggered on failed authentication attempts.

### Server Events

* `PendingRestart`
  Triggered when the server requires a restart.

### Playback Events

* `PlaybackStart`
  Triggered when media playback starts.
* `PlaybackProgress`
  Triggered during playback progress updates.
* `PlaybackStop`
  Triggered when playback stops.

### Plugin Lifecycle Events

* `PluginInstalling`
  Triggered when a plugin installation starts.
* `PluginInstalled`
  Triggered when a plugin installation completes successfully.
* `PluginInstallationFailed`
  Triggered when a plugin installation fails.
* `PluginInstallationCancelled`
  Triggered when a plugin installation is cancelled.
* `PluginUpdated`
  Triggered when a plugin is updated.
* `PluginUninstalled`
  Triggered when a plugin is uninstalled.

### Session Events

* `SessionStart`
  Triggered when a new user session starts.

### Task Events

* `TaskCompleted`
  Triggered when a scheduled or background task completes.

### Subtitle Events

* `SubtitleDownloadFailure`
  Triggered when a subtitle download fails.

### User Management Events

* `UserCreated`
  Triggered when a user is created.
* `UserDeleted`
  Triggered when a user is deleted.
* `UserUpdated`
  Triggered when user information is updated.
* `UserPasswordChanged`
  Triggered when a user password is changed.
* `UserLockedOut`
  Triggered when a user account is locked out.