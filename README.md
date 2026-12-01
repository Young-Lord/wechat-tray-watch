# wechat-tray-watch

[![ci](https://github.com/Young-Lord/wechat-tray-watch/actions/workflows/ci.yml/badge.svg)](https://github.com/Young-Lord/wechat-tray-watch/actions/workflows/ci.yml)

Shows desktop previews for new unread WeChat messages when the tray icon starts
blinking. The edge starts a read-only `wxcli` worker that polls immediately and
then every 10 seconds. It exits when blinking stops or after 10 polls, whichever
comes first, and won't start again until the next blink burst.

Each poll shows at most one preview per unmuted chat. Private chats use the
contact remark or nickname; group chats use the group name. Images and voice
messages use placeholders. Avatars come from the local cache, with the WeChat
icon as fallback. The worker reads only recent sessions (with 10 seconds of
lookback at startup) and remembers what's shown only for that burst. There is
no generic notification if a blink yields no qualifying message.

## How detection works

On KDE Plasma (Wayland or X11) the WeChat tray icon is a `StatusNotifierItem`
(`Id=wechat`, session-bus name `org.kde.StatusNotifierItem-<pid>-<n>`).
Measured behaviour of `wechat-universal-bwrap` 4.1.1.7: while blinking it emits
`NewIcon` exactly every 500 ms, alternating between two icon pixmaps. Nothing
else changes — `Status` stays `Active` and `ToolTip` carries no unread text.

So the daemon watches `NewIcon` / `NewAttentionIcon` (plus `NewStatus ==
NeedsAttention` for other clients) and treats "≥2 updates within `--quiet`
seconds" as blinking. The service name is discovered through
`org.kde.StatusNotifierWatcher`, so WeChat restarts are handled automatically.

## Requirements

- KDE Plasma with a StatusNotifierItem-based tray
- C build: `gcc` or `clang` + `pkg-config` + libsystemd (headers ship with the `systemd` package)
- Runtime previews: `bwrap` and [wxcli](https://github.com/Young-Lord/wxcli)
  with `preview-watch` on `PATH`. Install the `previews` extra for avatars:
  `uv tool install --reinstall '/path/to/wxcli[previews]'`. Use your existing
  wxcli account/key configuration.

## Build and run

```sh
make                                   # builds ./wechat_tray_watch (sd-bus, ~27 KB)
./wechat_tray_watch                    # run in foreground
./wechat_tray_watch --debug            # log every icon update
./wechat_tray_watch --probe 10         # observe for 10s without reading or notifying
./wechat_tray_watch --test             # send one notification and exit
```

The daemon is event driven: there is no DB reader or polling when idle. The
worker runs in a read-only Bubblewrap sandbox with an isolated network
namespace. Previews and avatar pixels stay in memory; the daemon requests
transient notifications from KDE.

Knobs: `--item-id wechat`, `--quiet 1.5`, `--min-updates 2`,
`--wxcli /path/to/wxcli`, `--icon wechat-universal` (icon name or absolute PNG
path). `--summary` and `--body` customize `--test` only. Clicking a preview
activates the WeChat tray item; a new preview updates that chat's still-open
notification instead of stacking.

## Install as user service

```sh
mkdir -p ~/.config/systemd/user
ln -sf ~/Projects/wechat-tray-watch/systemd/wechat-tray-watch.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now wechat-tray-watch.service
journalctl --user -u wechat-tray-watch -f
```

## License

MIT, see [LICENSE](LICENSE).
