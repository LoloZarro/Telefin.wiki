<h1 align="center">Telefin</h1>
<p align="center">
  <img width="1536" height="1024" alt="GithubBannerTelefin" src="https://github.com/user-attachments/assets/6238e069-c406-4bee-8175-75fd1708e314" />
</p>

## About

**Telefin** is a Jellyfin plugin that enables **Telegram notifications for Jellyfin events**.
It allows Jellyfin administrators to configure **Telegram bots on a per-user basis**, giving each user full control over which events they want to be notified about and how those notifications look.

Every supported Jellyfin event can be individually enabled or disabled, and each event message is fully customizable using a powerful **placeholder system**. This makes Telefin suitable for both simple alerts and highly detailed, personalized notifications.

Telefin is designed to be lightweight, flexible, and easy to configure directly from the Jellyfin admin interface.

---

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