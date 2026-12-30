# OwnersQOLmods updates

Signed builds for Minecraft Java 26.4.1. Use one client JAR per instance. The server plugin is optional and enables invite-only shared build checklists.

| Download | Install |
| --- | --- |
| [OwnersQOLmods 1.18.1](https://raw.githubusercontent.com/Half0wner/OwnersQOLmods-Updates/main/OwnersQOLmods-1.18.1-mc26.4.1.jar) | Close Minecraft, replace the previous mod in the instance's `mods` folder, and launch Fabric with Fabric API. |
| [OwnerBuildSync 1.1.0](https://raw.githubusercontent.com/Half0wner/OwnersQOLmods-Updates/main/OwnerBuildSync-1.1.0-mc26.4.1.jar) | Stop Paper, replace the old plugin in `plugins`, keep its data folder, then start the server. |

## Client

The first install is manual. **K → Updates** controls automatic downloads, Stable or Beta selection, manual checks, release notes and rollback. Stable automatic updates are on by default. Each enabled launch contacts GitHub for the signed release information. No GitHub login is needed. The updater does not send game data or server addresses.

When a newer build is available the client verifies the download, starts a local Java helper and waits for Minecraft to exit. Quit the game fully before relaunching. The helper replaces the original JAR at its existing filename. Check the version inside the Updates screen. A launcher-managed pack may overwrite local changes.

After the first successful automatic or in-menu upgrade, Rollback restores the previous client JAR on exit and disables automatic updates. To recover if Minecraft cannot launch, close the game and copy `config/ownersqol-updates/previous.bak` over the mod JAR. Set `automatic=false` in `config/ownersqol-updates/settings.properties` before restarting.

## Client publishing

The owner has authorized **karmaptx** to publish client builds independently. This gives both publishers the ability to distribute code that runs on players’ computers. Only enable automatic updates if you trust both publishers.

[Publisher app for karmaptx](https://raw.githubusercontent.com/Half0wner/OwnersQOLmods-Updates/main/OwnersQOL-Publisher-1.0.zip) · [Stable client feed](OwnersQOLmods-stable-26.4.1.txt) · [Publisher authorization](karmaptx-client-26.4.1.auth)

Extract the ZIP, run `Start-Publisher.cmd`, select your channel, and sign a tested full client JAR based on 1.18.1 or later. Use Git with your own GitHub login or export both files and upload them together. The publisher uses your existing local keystore. Keep passwords and private keys off GitHub. Players do not need this app.

## Paper

Server updates are off by default. After the first start, set `automatic=true` in `plugins/OwnerBuildSync/updates.properties` to opt in. Choose `channel=stable` or `channel=beta`. The plugin checks on startup and stages a newer verified JAR in the server's update directory for the following restart. It never restarts the server. The backup is `plugins/OwnerBuildSync/previous.bak`. Keep your own data backups.

## Release verification

The client and plugin each verify Ed25519 signatures on their own Minecraft version and channel manifests and check the SHA-256 digest and metadata of the matching JAR. The Beta setting selects a beta only when it is newer than Stable. The client checks the owner feed and a separate signed feed for karmaptx and selects the newest eligible version. Version 1.18.0 installs the owner-signed 1.18.1 first. Paper trusts only the original owner key.

| File | SHA-256 |
| --- | --- |
| Client 1.18.1 | `4f810cae5518e3b2217ec2d2c3f26fdf33eb11fbefcc842576dc2f2c8f1f1dee` |
| Paper 1.1.0 | `4dc210382c1874591b57f45e5b96f400a576c05ba601fd66b464f8c691fa9547` |
