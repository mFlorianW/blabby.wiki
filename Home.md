<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/mFlorianW/blabby/images/logo-dark.svg">
    <img src="https://raw.githubusercontent.com/wiki/mFlorianW/blabby/images/logo-light.svg" alt="Blabby" width="120">
  </picture>
</p>

<h3 align="center">A touch-friendly controller for the UPnP speakers in your home</h3>

<p align="center">
  Browse the music on your network and play it on any UPnP renderer,<br>
  from a Raspberry Pi with a touch display.
</p>

<p align="center">
  <a href="https://github.com/mFlorianW/blabby/actions/workflows/build.yml"><img src="https://github.com/mFlorianW/blabby/workflows/Blabby%20CI/badge.svg" alt="Blabby CI"></a>
  <img src="https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus" alt="C++20">
  <img src="https://img.shields.io/badge/Qt-6.5%2B-41CD52?logo=qt&logoColor=white" alt="Qt 6.5+">
  <img src="https://img.shields.io/badge/license-GPL--2.0--or--later-blue" alt="GPL-2.0-or-later">
</p>

<p align="center">
  <a href="https://github.com/mFlorianW/blabby/wiki/Architecture"><b>Architecture</b></a> ·
  <a href="https://github.com/mFlorianW/blabby/wiki/Architecture-Decision-Records"><b>Decisions</b></a> ·
  <a href="https://github.com/mFlorianW/blabby/wiki/Tutorial-Writing-a-Provider"><b>Write a Provider</b></a> ·
  <a href="https://mflorianw.github.io/blabby"><b>API docs</b></a> ·
  <a href="https://github.com/mFlorianW/blabby/blob/main/CONTEXT.md"><b>Glossary</b></a>
</p>

---

## What Blabby does

| | |
|---|---|
| 📚 **Library** | Browse the media of every **Source** on your network, such as UPnP MediaServers. Large folders load page by page as you scroll. |
| 🔊 **Renderers** | Discovers UPnP **Renderers**, remembers them across restarts, shows whether they are Online or Offline, and lets you Forget old ones. |
| ▶️ **Now Playing** | Shows and controls whatever the **Active Renderer** plays, even if another app started it: play, pause, stop, seek, Volume and Mute. |
| 🎶 **Queue** | Blabby's own play queue: play now, play next, add whole albums. When you switch speakers, it moves to the new Renderer at the same position. |
| 🎛️ **Mini player** | The Current Track and transport controls on every screen. |

> [!NOTE]
> Blabby is a hobby project in early development: expect missing features and rough edges.

## Explore the wiki

<table>
<tr>
<td width="33%" valign="top">

### 🏗️ [[Architecture]]

The modules and how they depend on each other, how startup, browsing and playback work at runtime, and how the
code is tested.

</td>
<td width="33%" valign="top">

### 🧭 [[Decisions|Architecture-Decision-Records]]

Why Blabby pages instead of caching, why the Playing screen trusts the Renderer, and why the Queue advances
itself.

</td>
<td width="33%" valign="top">

### 🧩 [[Write a Provider|Tutorial-Writing-a-Provider]]

A step-by-step tutorial for adding a new kind of Source as a plugin, with a working example.

</td>
</tr>
</table>

## The big picture

```mermaid
flowchart LR
    subgraph net["Your network"]
        ms[("MediaServer<br/>(NAS, PC, …)")]
        mr["MediaRenderer<br/>(speaker)"]
    end
    subgraph pi["Raspberry Pi"]
        ui["Blabby<br/>touch UI"]
        prov["Provider plugins"]
        core["Multimedia core<br/>Sources · Renderers · Queue"]
        upnp["UPnP AV<br/>control point"]
    end
    ui --> core
    prov --> core
    core --> upnp
    upnp <-- "browse" --> ms
    upnp <-- "control & events" --> mr
    ms -. "audio stream" .-> mr
```

Blabby never touches the audio itself: it tells the Renderer *what* to play, and the Renderer streams it directly
from the Source.

## Quick start

```sh
git clone https://github.com/mFlorianW/blabby.git && cd blabby
cmake --preset debug
cmake --build --preset debug
QT_QPA_PLATFORM=offscreen ctest --preset test   # run the tests headless
cmake --install build && build/install/bin/blabby
```

You need Qt 6.5 or newer, [llhttp](https://github.com/nodejs/llhttp) and the Roboto font (`fonts-roboto` /
`ttf-roboto`). See the [README](https://github.com/mFlorianW/blabby#readme) for details.

## Speak the language

Code, issues and docs all use the same words. A few you will meet everywhere:

**Source**: something to browse, such as a MediaServer &nbsp;·&nbsp; **Item**: a **Container** or a **Playable**
&nbsp;·&nbsp; **Renderer**: something that plays &nbsp;·&nbsp; **Active Renderer**: the one Blabby controls
&nbsp;·&nbsp; **Current Track**: what the Renderer reports &nbsp;·&nbsp; **Queue**: Blabby's play queue

All terms are in the [glossary](https://github.com/mFlorianW/blabby/blob/main/CONTEXT.md).

## Contributing

Work is tracked in [GitHub Issues](https://github.com/mFlorianW/blabby/issues). Specs carry the
[`spec`](https://github.com/mFlorianW/blabby/issues?q=is%3Aissue+label%3Aspec) label. Branches are named
`feature/issue<N>-<slug>`, and every pull request is built, tested and linted by CI.
