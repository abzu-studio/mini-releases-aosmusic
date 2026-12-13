<div align="center">

# tune

**YouTube Music without a browser, through yt-dlp and mpv, from the companion app and the desktop.**<br>
The music of [Agent OS](https://github.com/abzu-studio/agent-os), on its own.

[![Release](https://img.shields.io/github/v/release/abzu-studio/mini-releases-tune?label=release&color=3341c9&style=flat-square)](https://github.com/abzu-studio/mini-releases-tune/releases/latest)
[![Signed](https://img.shields.io/badge/builds-signed-3341c9?style=flat-square)](https://github.com/abzu-studio/agent-os/blob/main/docs/supply-chain.md#tool-releases)
[![Rust](https://img.shields.io/badge/rust-LTO-0c1117?style=flat-square)](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/tune)
[![License: MIT](https://img.shields.io/badge/license-MIT-0c1117?style=flat-square)](LICENSE)

[Install](#install) · [Releases](https://github.com/abzu-studio/mini-releases-tune/releases) · [Agent OS](https://github.com/abzu-studio/agent-os) · [Issues](https://github.com/abzu-studio/agent-os/issues)

</div>

YouTube Music for Agent OS (module `tune`), without a browser. YouTube
Music's own web API answers search, feeds, lists, radio and lyrics; yt-dlp
finds a song's audio stream and mpv plays it, audio only. tune is the
small daemon in between: queue, endless radio, home feed, Explore (charts and
new releases), library, history, likes, synced lyrics, and a socket the
companion tab, the Super+Y picker and the CLI talk to.

![YouTube Music on the companion app: the song playing with its controls, and the home feed](companion.jpg)

**Terms.** YouTube Music has no public API, and playing its streams outside
YouTube's own player breaks YouTube's terms of service. The risk is YouTube
throttling or blocking these requests, or yt-dlp breaking until it is updated
(`sudo pacman -Syu yt-dlp`). Signed out, no Google account is used and likes are kept
on this machine. Signed in, your account reads its feed, library, likes and
radio and sends your likes, as YouTube Music's web page would; songs' streams
are still fetched without it, so a block on those never touches the account
(and plays don't reach your history). There are no ads.

```
tune pick          # your feed; type to search (Super+Y)
tune play <video id> [LM|open]            # LM: on through your likes, open: the opened list
tune toggle | next | prev | like | dislike | seek 90 | vol 40 | up 2
tune add <video id> | drop 0 | shuffle | clear   # Up next: play next, remove, shuffle, empty
tune search daft punk | home | explore | likes | library | history | open <id> | lyrics | state    # JSON
tune login | logout                       # your YouTube Music account
tune quit          # stop and close the player now
```

## How it works

```
app tab ─ deck ─┐                                              ┌─ curl: YouTube Music's API (lists, radio), LRCLIB (lyrics)
Super+Y picker ────┼─ $XDG_RUNTIME_DIR/tune.sock ─ tune ─┼─ yt-dlp (a song's stream URL, nothing else)
tune <cmd> ────┘                                              └─ mpv --no-video (JSON IPC) ─ MPRIS "YouTube Music"
```

- **On demand.** `tune.socket` starts the daemon on the first command.
  mpv starts on the first song and quits after ten minutes with nothing
  playing and nobody watching; the daemon exits 30 s later. curl runs once
  per request; yt-dlp only to find a song's stream, then exits.
- **Cost.** mpv about 95 MB PSS while it plays (Brave with YouTube Music's page
  was about 600 MB). The daemon is one ~450 KB binary at under 1 MB PSS,
  single-threaded in `poll(2)`.
- **Start time.** A song's stream takes about 3 s to find, and YouTube holds a
  fresh stream back a few seconds more, so the first song starts in 3 to 9 s.
  The next song in the queue is found while the current one plays, so Next
  and the move to the next song are instant. Streams expire after some hours;
  after a long pause tune fetches a fresh one once and resumes.
- **Radio.** Playing a song queues YouTube Music's mix for it (Up next): the
  API's `next` with the song's `RDAMVM` mix, then the mix's own next pages as
  it runs out, so it never repeats or runs dry. Playing a liked song with `LM`
  queues your likes instead. Up next can be edited: `add` plays a song next,
  `drop` removes one, `shuffle` and `clear` act on the rest.
- **Dislike** skips the song and keeps it out of every later radio
  (`~/.local/share/tune/disliked`); signed in, it is sent to your account
  too.
- **Lyrics.** `lyrics` asks [LRCLIB](https://lrclib.net) (free, no key) for
  synced lyrics, picking the match closest to the song's length, and YouTube
  Music for its own lyrics tab at the same time; synced lines win
  (`{"lyrics":{"id":..,"lines":[[seconds,"line"],..]}}`, which the apps follow
  as the song plays), else plain text (`"text"`). Asked once per song, kept
  until the daemon exits.
- **MPRIS.** mpv-mpris publishes `org.mpris.MediaPlayer2.mpv.YouTube_Music.*`
  with Identity "YouTube Music", title, artist, album and art (`mpris:artUrl`,
  a file in `$XDG_RUNTIME_DIR/tune/`). The mixer's stream is named
  "YouTube Music" too. mpv runs with `--no-config`, so your own mpv settings
  don't change it.
- **Protocol.** One text command per line in; JSON lines out:
  `{"state":{..}}` (sent to `watch`ers on every change), `{"list":"search"|"likes"|"library"|"open","items":[..]}`,
  `{"list":"home"|"explore","shelves":[{"title":..,"items":[..]}]}` (home `null`: the account
  changed, ask again), `{"lyrics":{..}}`
  and `{"err":".."}`.
- **The API.** YouTube Music's web API (InnerTube, `src/yt.rs`) through curl,
  one small request each, read by one row parser for every list:
  `search` twice at once (everything, for the top result, albums, artists and
  playlists; and songs only), `FEmusic_home` and its next two pages,
  `FEmusic_explore` and `FEmusic_charts` (each cached ten minutes),
  `FEmusic_liked_playlists`, `FEmusic_history`, `VLLM` (your likes, page by
  page), and an album or playlist's own page. An artist opens to their Songs
  playlist. Search, the radio and a list open in well under a second where
  yt-dlp took two to three.
- **Sign-in.** `tune login` (or Sign in in the companion app) opens Google's own
  sign-in page in a plain Brave window with a throwaway profile in
  `$XDG_RUNTIME_DIR`. You type your password there, never anywhere else, and
  close the window once YouTube Music shows. (Google refuses to sign in a
  browser driven over DevTools, so nothing watches that window.) tune then
  opens the profile headless, reads its youtube.com cookies (only those) over
  the DevTools pipe into `~/.local/share/tune/cookies` (mode 600), and
  deletes the profile. Since no browser keeps
  that session, YouTube doesn't rotate the cookies away. Requests carry them
  with the `SAPISIDHASH` header the web player sends. `logout` deletes them.
- **Likes**, signed out, live in `~/.local/share/tune/likes`, one song per
  line; signed in, they're your account's Liked music.

Credits: the API notes of [Kaset](https://github.com/sozercan/kaset) (MIT),
a macOS YouTube Music app, showed the way to the radio's continuation,
search's filters, history, lyrics and dislikes; tune's code is its own.

Dependencies: `rustix` (`poll`), already in the workspace. JSON is read by
hand (`src/json.rs`), SHA-1 for the sign-in header too (`src/yt.rs`).
Packages: `packages/music.txt` (mpv, mpv-mpris, yt-dlp); curl (pacman's own) and Brave are
in the base.

## macOS

![tune on macOS: now playing with seek and volume, and the home feed](macos/screenshot.jpg)

YouTube Music as a macOS app (macOS 26, Apple silicon or Intel), drawn with
the [Liquid Glass UI](https://liquidglass.onemorethink.dev) kit: what's playing with seek, transport, like and volume, and beside it
search, your home feed, library, likes, opened albums and Up next. It is one
more client of this same daemon, bundled inside the app and started by it
when needed; the app watches only while its window shows, and the music
plays on without it. The media keys and Control Center's Now Playing control
it. It has the same Explore, lyrics, history, dislike and Up next editing as
the companion tab. Playback needs mpv and yt-dlp from [Homebrew](https://brew.sh)
(`brew install mpv yt-dlp`; the app says so when they are missing). Sign-in
opens Google's page in Brave, Chrome or Edge, whichever is installed. Its accent colour follows your Mac's (System Settings, Appearance), or pick one in View > Accent; every Agent OS app shares the pick.

## Install

In [Agent OS](https://github.com/abzu-studio/agent-os) it is already there. On its own, on any x86-64 Linux with
a Wayland desktop: download the latest release, check its signature against
the Agent OS release key, and put it on your `PATH`.

```sh
u=https://github.com/abzu-studio/mini-releases-tune/releases/latest/download
curl -fLO $u/tune-x86_64.tar.gz -fLO $u/SHA256SUMS -fLO $u/SHA256SUMS.sig
curl -fLo release-signers https://raw.githubusercontent.com/abzu-studio/agent-os/main/.github/release-signers
ssh-keygen -Y verify -f release-signers -I release@agent-os -n file -s SHA256SUMS.sig < SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS
tar xf tune-x86_64.tar.gz && install -Dm755 -t ~/.local/bin tune/tune
```

### macOS

A full macOS app on the Liquid Glass UI kit, for macOS 26 or later on Apple silicon or
Intel. Download [`tune-macos.dmg`](https://github.com/abzu-studio/mini-releases-tune/releases/latest/download/tune-macos.dmg)
with `SHA256SUMS` and its signature, check them the same way (`shasum -a 256
-c --ignore-missing SHA256SUMS` after `ssh-keygen -Y verify`), open it and
drag tune to Applications. The app is open source and not notarized by Apple, so
macOS refuses it the first time: choose **Open Anyway** in System Settings,
Privacy & Security, or run `xattr -dr com.apple.quarantine /Applications/tune.app`
once.

## Source

This repository is a read-only mirror of
[`tools/crates/tune`](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/tune), updated on every change
to it. Issues, ideas and pull requests go to [Agent OS](https://github.com/abzu-studio/agent-os).
