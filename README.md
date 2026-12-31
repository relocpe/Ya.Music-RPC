# Ya.Music RPC

A macOS menu bar app that sends the current track from the Yandex Music desktop app to Discord Rich Presence and shows a mini player.

![](docs/screenshot-1.png)

![](docs/screenshot-2.png)

Features:

- "Listening" status in Discord with the cover and track progress;
- track title in the menu bar;
- a card with controls: pause, skip tracks, like, seek;
- launch at login.

## Requirements

- macOS 13 or later, Apple Silicon.
- The Yandex Music desktop app (tested with version 5.112.0).
- A Discord Application ID to show the status.

## Install

1. Download the dmg from [releases](https://github.com/relocpe/Ya.Music-RPC/releases/latest).
2. Drag `Ya.Music RPC.app` to the Applications folder.
3. The app is ad-hoc signed. On first launch, right-click it and choose "Open", or remove the quarantine:

   ```bash
   xattr -dr com.apple.quarantine "/Applications/Ya.Music RPC.app"
   ```

The app has no Dock icon and runs only in the menu bar.

## Setup

The configuration is stored in `~/.config/ya-music-rpc/config.json` and is partly available in the settings window.

### Discord Application ID

Without it the Discord status is not shown. The menu bar keeps working.

1. Create an application at <https://discord.com/developers/applications>. Its name is shown in the status, for example "Yandex Music".
2. Copy the Application ID on the General Information tab.
3. Set it in `discordClientId` or in the `YA_MUSIC_RPC_CLIENT_ID` environment variable. The environment variable takes priority.
4. Click «Переподключить» in the app settings.

### Options

| Key | Default | Description |
| --- | --- | --- |
| `discordClientId` | `""` | Discord Application ID |
| `useListeningActivityType` | `true` | "Listening" activity type instead of "Playing" |
| `inspectorPort` | `9229` | Yandex Music inspector port |
| `pollIntervalSeconds` | `1.0` | Poll interval, seconds |
| `showTextInMenuBar` | `true` | Show the track title in the menu bar |
| `showCoverInMenuBar` | `true` | Show the cover in the menu bar |
| `menuBarMaxChars` | `34` | Maximum text length in the menu bar |
| `menuBarMaxWidth` | `130` | Maximum text width, pt |
| `discordCoverSize` | `400` | Cover size for Discord, px |
| `menuCoverSize` | `600` | Cover size in the card, px |
| `showSearchButton` | `false` | Button in the status that searches for the track on music.yandex.ru |

## How it works

The app sends the `SIGUSR1` signal to the Yandex Music process, and Electron opens the inspector on `127.0.0.1:9229`. Over the Chrome DevTools Protocol the app reads the current track and playback position. The status is sent to Discord over the local `discord-ipc-0` socket.

## Build

```bash
git clone https://github.com/relocpe/Ya.Music-RPC.git
cd Ya.Music-RPC
./build.sh            # build/Ya.Music RPC.app
./package.sh          # build and dmg
```

Only `swiftc` from the Command Line Tools is required. Xcode is not needed.

## Troubleshooting

Run the diagnostics:

```bash
"/Applications/Ya.Music RPC.app/Contents/MacOS/YaMusicRPC" --diagnose
```

Use `--verbose` for detailed output. The log is saved to `~/.config/ya-music-rpc/log.txt`.

- **App is not running.** Open Yandex Music.
- **Port 9229 is busy.** Another Node.js process with `--inspect` is using it. Close that process. `SIGUSR1` always opens the inspector on 9229, so `inspectorPort` helps only if Yandex Music itself was started with `--inspect=<port>`.
- **The status does not show in Discord.** Check that "Display current activity as a status message" is enabled in Discord and that `discordClientId` is set.
- **Wrong status type.** It is set by `useListeningActivityType`: `true` for "Listening", `false` for "Playing".
- **Stopped working after a Yandex Music update.** The new version may have the inspector disabled.

## License

MIT, see [LICENSE](LICENSE).

This is an unofficial project and is not affiliated with Yandex or Discord.
