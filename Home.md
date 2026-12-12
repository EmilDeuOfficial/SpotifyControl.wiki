# SpotifyControl Wiki

Welcome to the SpotifyControl wiki. Use the sidebar to navigate between pages.

> ## Without Spotify Premium only a limited version works
>
> **The full mod needs Spotify Premium.** Spotify only lets Premium accounts create the app the mod logs in
> with, and its Web API only lets Premium accounts control playback. Without Premium, use **local mode**: the
> mod then steers the Spotify app on your PC through the media controls of Windows. It shows the current song
> with its cover and lyrics and can play, pause and skip, but there is no search, no playlists, no liked
> songs and no queue. Windows only.

## What is SpotifyControl?

SpotifyControl is a Fabric mod that puts a Spotify client into Minecraft. A full overlay in the
Spotify colour theme opens on a key combination, connects to your own Spotify account over the
official Web API, and lets you search, browse your library, manage playlists and control playback
without alt-tabbing.

This means:
- Playback control, search and playlist management from inside the game
- Listening parties where everyone on the server hears the same music
- No audio ripping: sync mode drives each player's own Spotify, broadcast mode streams the host's
  desktop audio through Simple Voice Chat

## Quick Start

1. Install [Fabric Loader](https://fabricmc.net/use/) for Minecraft 1.21.x or 26.x
2. Download [Fabric API](https://modrinth.com/mod/fabric-api) and place it in your `mods/` folder
3. Drop `SpotifyControl_1.3_1.21.x_BETA.jar` (Minecraft 1.21.x) or `SpotifyControl_1.3_26.x_BETA.jar` (26.x) into your `mods/` folder
4. Create an app at [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard) with
   redirect URI `http://127.0.0.1:8888/callback`
5. Start the game, press Ctrl + M, open Settings, paste the client ID and click Connect to Spotify

## Wiki Pages

| Page | Description |
|---|---|
| [Installation](Installation) | How to install and set up the Spotify app |
| [Commands](Commands) | All `/spotifycontrol` commands with examples |
| [Permissions](Permissions) | Permission levels and LuckPerms Fabric setup |
| [Configuration](Configuration) | Every config option explained |
| [Listening Parties](Listening-Parties) | Sync mode, broadcast mode and the audio source |
| [Streaming only Spotify](Streaming-Only-Spotify) | Step by step, so the party hears the music and nothing else |
| [FAQ](FAQ) | Common questions and troubleshooting |

## Compatibility

| | |
|---|---|
| Minecraft | 1.21 to 1.21.11 and 26.1 to 26.4 |
| Fabric Loader | 0.16+ |
| Fabric API | Latest for your Minecraft version |
| Java | 21+ |
| Simple Voice Chat | 2.5+, optional |

Forge, NeoForge and Quilt are not supported. One jar covers the whole 1.21 line and another one all of 26.x. It needs Java 25 on 26.x. Each jar detects the
Minecraft version on startup and loads the matching client implementation.

## License

[MIT with the Commons Clause](https://github.com/EmilDeuOfficial/SpotifyControl/blob/main/LICENSE): you may
use, change and share the mod for free, but you may not sell it, neither as it is nor changed. Releases up to
1.2 were published under plain MIT. Bundled fonts keep their own licenses.
