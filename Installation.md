## Installation Guide

Telefin can be installed by adding its plugin repository to Jellyfin.

> [!NOTE]
> The required minimum Jellyfin server version is 10.11.0!

### Prerequisites

* A running Jellyfin server (min. version: 10.11.0)
* Administrative access to the Jellyfin dashboard

### Add Plugin Repository

1. Open the Jellyfin **Admin Dashboard**
2. Navigate to **Plugins**
3. Select the **Repositories** tab
4. Click **Add Repository**
5. Enter the following values:
   * **Repository Name:** `Telefin`
   * **Repository URL:**
     ```
     https://raw.githubusercontent.com/LoloZarro/Telefin/refs/heads/main/manifest.json
     ```
6. Save the repository
7. Restart Jellyfin

### Install the Plugin

1. Go to the **Catalog** tab in the Plugins section
2. Locate **Telefin**
3. Click **Install**
4. Restart Jellyfin

### Enable the Plugin

1. After restarting, return to **Admin Dashboard → Plugins**
2. Verify that **Telefin** is listed and enabled
3. Configure the plugin as required

### Updating

Updates are handled through the Jellyfin plugin catalog.
When a new version is published, Jellyfin will indicate that an update is available.

### Configuration

Please refer to the dedicated [wiki page](https://github.com/LoloZarro/Telefin/wiki/Configuration) for configuration.