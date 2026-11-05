Blabby is a controller for UPnP speakers on the local network. It lets a user browse media offered by **Sources**
and play it on a **Renderer**, typically from a Raspberry Pi with a touch display. This page describes how the
code is structured today. The decisions behind it are in [[Architecture Decision Records]].

- **Language / toolkit:** C++20, Qt 6.5+ (Core, Network, Xml, Gui, Quick), QML for the UI
- **Build:** CMake with presets (`debug`, `debug-clang`, `release`, `github-ci-debug`), tests with CTest + Qt Test /
  Qt Quick Test
- **External dependency:** [llhttp](https://github.com/nodejs/llhttp) for parsing HTTP in Blabby's own HTTP server

## Domain language

All code, tests, docs and issues use the terms from the glossary
[`CONTEXT.md`](https://github.com/mFlorianW/blabby/blob/main/CONTEXT.md). The most important ones:

| Term | Meaning |
|------|---------|
| **Provider** | A plugin that offers zero or more Sources and reports them as they appear or disappear. |
| **Source** | A named, browsable collection of Items, e.g. a MediaServer on the network. |
| **Active Source** | The one Source the user is currently browsing (at most one). |
| **Item** | An entry inside a Source: a **Container** (folder, album) or a **Playable** (song). |
| **Path** | The location of an Item within its Source; its format is defined by the Source. |
| **Artwork** | The picture of an Item's album. Artwork from the Source/Renderer wins; otherwise Blabby looks it up online. |
| **Renderer** | A device that plays Playables. Remembered once seen, recognised by device identity. |
| **Availability** | Online or Offline. Only an Online Renderer can play. **Forget** removes an Offline Renderer. |
| **Active Renderer** | The one Renderer Blabby sends playback to (at most one). |
| **Playback State** | No Media, Stopped, Playing or Paused. |
| **Current Track** | What the Renderer reports it is playing, whoever started it. |
| **Queue** | Blabby's single ordered list of Playables, always played on the Active Renderer. |
| **Current Entry** | The Playable the Queue is on — not necessarily the Current Track. |
| **Queue State** | Running or Idle, independent of the Renderer's Playback State. |
| **Hand Over** | Moving a Running Queue to a new Active Renderer at the last known position. |
| **Repeat / Shuffle** | Off/All/One and random order; both belong to the Queue, not to a Renderer. |
| **MediaServer / MediaRenderer** | The UPnP AV devices that Blabby presents as Sources / Renderers. |

## Building blocks

Blabby is split into small libraries with a strict one-way dependency direction: the protocol layers at the bottom
know nothing about the domain, the domain library knows nothing about the UI, and Sources come in through plugins.

```mermaid
flowchart TD
    subgraph app["Application"]
        shell["<b>shell</b><br/>blabby executable<br/>QML UI + view models"]
    end
    subgraph plugins["Provider plugins (loaded at runtime)"]
        msp["<b>providers/media_server</b><br/>MediaServerProvider"]
    end
    subgraph domain["Domain"]
        mm["<b>multimedia</b><br/>Blabby::Multimedia<br/>Provider, Source, Item,<br/>Renderer, Queue"]
        art["<b>artwork</b><br/>Blabby::Artwork<br/>online Artwork lookup"]
    end
    subgraph protocol["Protocol"]
        upnp["<b>upnpav</b><br/>Blabby::UPnPAV<br/>SSDP, descriptions, SOAP, GENA"]
        http["<b>http</b><br/>Blabby::Http<br/>small HTTP server"]
    end

    shell --> mm
    shell --> art
    shell --> upnp
    shell -. loads .-> msp
    msp --> mm
    msp --> upnp
    mm --> upnp
    upnp --> http
    http --> llhttp[(llhttp)]
    art --> net[(MusicBrainz /<br/>Cover Art Archive)]
```

| Directory | CMake target | Kind | Depends on |
|-----------|--------------|------|------------|
| `http/` | `Blabby::Http` | shared library | Qt Core, Network, llhttp |
| `upnpav/` | `Blabby::UPnPAV` | shared library | Qt Core, Network, Xml, `Blabby::Http` |
| `multimedia/` | `Blabby::Multimedia` | shared library | Qt Core, `Blabby::UPnPAV` |
| `artwork/` | `Blabby::Artwork` | shared library | Qt Core, Network, Gui |
| `providers/media_server/` | `Blabby::MediaServerProvider` | Provider plugin | `Blabby::Multimedia`, `Blabby::UPnPAV`, Qt Quick |
| `shell/` | `blabby` (+ `BlabbyShell::Object` and QML modules) | executable | `Blabby::Multimedia`, `Blabby::UPnPAV`, `Blabby::Artwork` |
| `upnpav_test_helper/` | `Blabby::UPnPAVTestHelper` | test-only | doubles for devices, SOAP, events, discovery, clock |
| `multimedia_test_helper/` | `Blabby::MultimediaTestHelper` | test-only | `TestProvider`, `TestSource`, `InMemoryRendererStore` |

Each library keeps its public headers in `src/` and implementation details in `src/private/`, has its own
`LoggingCategories`, and has a `test/` directory next to `src/`.

### http — `Blabby::Http`

A minimal asynchronous HTTP/1.1 server (`Http::Server`, `ServerRequest`, `ServerResponse`) on top of `QTcpServer`.
Requests are parsed with llhttp (`RequestDeserializer`) and responses written by `ResponseSerializer`. Its only
purpose today is to receive UPnP event notifications (GENA `NOTIFY`) from devices.

### upnpav — `Blabby::UPnPAV`

The UPnP AV control point. It knows UPnP, not Blabby's domain.

- **Discovery:** `ServiceProvider` listens for SSDP on `239.255.255.250:1900` (through `ServiceDiscoveryBackend`),
  fetches device and service descriptions (`DescriptionFetcher`, `DeviceDescriptionParser`,
  `ServiceControlPointDefinitionParser`), validates them, and reports `serviceConnected` / `serviceDisconnected`.
  Devices expire after their announced `max-age` unless they re-announce, measured with an injectable `Clock`.
- **Devices:** `MediaDevice` is the base of `MediaServer` (ContentDirectory, ConnectionManager) and `MediaRenderer`
  (AVTransport, RenderingControl, ConnectionManager). Per-service validators reject devices missing required
  actions or state variables.
- **Actions:** each SOAP action returns a `PendingSoapCall`; the typed result is read with a response class
  (`BrowseResponse`, `GetPositionInfoResponse`, `GetVolumeResponse`, …). Transport goes through `SoapBackend`
  (`HttpSoapBackend` in production).
- **Events:** `EventBackend` / `HttpEventBackend` subscribe to device events and receive them through an
  `Http::Server`; `LastChangeReader` decodes the AVTransport/RenderingControl `LastChange` variable.
- **Objects:** `MediaServerObject` (built by `MediaServerObjectBuilder` from DIDL-Lite) is the UPnP view of a
  browse result.

Every external interaction (network, HTTP, clock) sits behind a backend interface with a factory, so that the
whole layer is tested against doubles from `upnpav_test_helper`.

### multimedia — `Blabby::Multimedia`

The domain model, independent of the UI and of the concrete source of media.

- **Browsing:** `Provider` is the plugin base class; it has a name and `ProviderVersion`, offers `sources()` and
  signals `sourceAdded` / `sourceRemoved`. `ProviderLoader` loads Provider plugins from directories at startup.
  `Source` is a navigable collection of `Item`s addressed by Path; `browsePage()` returns a `PendingPage` so a large
  Container is delivered in pages ([[ADR 0001|ADR-0001-Paged-Source-Browsing-Without-Cache]]). `NavigationStack`
  (private) tracks the navigation within a Source.
- **Playing:** `RendererProvider` discovers MediaRenderers through `UPnPAV::ServiceProvider` and turns them into
  `Renderer`s. Every Renderer seen is remembered in a `RendererStore` (`JsonRendererStore` writes
  `renderers.json` in the app data directory), is Offline after a restart until rediscovered, and can be Forgotten.
  `Renderer` exposes Availability, Playback State, Current Track, Volume, Mute, position and seek; position is
  polled every second while tracked, because UPnP does not event it
  ([[ADR 0002|ADR-0002-Playing-Screen-Reflects-The-Renderer]]).
- **Queue:** `Queue` is Blabby's in-memory list of Playables with Current Entry, Queue State and Hand Over
  (Repeat and Shuffle are defined in the glossary but not implemented yet). It plays one entry at a time and advances itself when the Renderer finished the Current Entry
  ([[ADR 0003|ADR-0003-Blabby-Advances-The-Queue]]).

### artwork — `Blabby::Artwork`

Looks up the Artwork of an album on the internet when neither the Source nor the Renderer supplies one.
`Artwork::Lookup` is the interface; `OnlineLookup` queries MusicBrainz for the release group and fetches the
front cover from the Cover Art Archive (via the private `MusicBrainzService`). The outcome — found or not — is
kept for the lifetime of the instance, so each album is looked up once. Network and time are injected
(`HttpBackend`/`NetworkHttpBackend`, `Scheduler`/`SteadyScheduler`) so the service's rate limit and failures are
tested without the internet or real waiting.

### providers/media_server — `MediaServerProvider`

The Provider plugin that presents each UPnP MediaServer on the network as a Source. `MediaServerProvider` reacts
to `UPnPAV::ServiceProvider` discoveries; `MediaServerSource` maps Paths to ContentDirectory `Browse` calls and
`MediaServerObject`s to `Multimedia::Item`s. It is installed into the provider directory and loaded at runtime by
`ProviderLoader` — new kinds of Sources (e.g. a USB stick) are added as further plugins without touching the shell.
See [[Tutorial: Writing a Provider|Tutorial-Writing-a-Provider]].

### shell — the `blabby` application

The Qt Quick application. `main.cpp` registers the QML types, creates the `OnlineLookup` and registers the
`ArtworkImageProvider` (`image://artwork/?artist=…&album=…`) before loading `MainWindow.qml`.

**C++ view models** (`shell/src/`), all owned by `QmlSingletonRegistry` and exposed to QML as the
`Blabby.Singleton` singleton:

| Class | Role |
|-------|------|
| `MediaSourceModel` | Lists all Sources of all loaded Providers; holds the Active Source. |
| `MediaItemModel` | The Items of the Active Source; navigation and paged loading via `canFetchMore`/`fetchMore`. |
| `MediaRendererModel` | All remembered Renderers with their Availability; holds the Active Renderer. |
| `ActiveRendererController` | Follows the Active Renderer for the Now Playing screen: name, Playback State, Current Track, position. |
| `QueueModel` | Wraps `Multimedia::Queue` for the Queue screen. |

The registry also wires the models together, e.g. a change of Active Source feeds `MediaItemModel`, and tapping a
Playable in the Library calls `QueueModel::appendAndPlay`.

**QML modules** (`shell/src/Blabby/`):

- `Blabby.Theme` — the `Theme` singleton (colours, typography, spacing).
- `Blabby.Controls` — reusable, domain-free controls (`Button`, `IconButton`, `Slider`, `Card`, `Dialog`, `Toast`,
  `NavigationRail`, `Artwork`, …).
- `Blabby.Shell` — the screens: `MainWindow` with a `NavigationRail` switching between `NowPlayingView`,
  `LibraryView`, `QueueView` and `RenderersView`, plus `MiniPlayer` and the context menus.

## Runtime view

### Startup

```mermaid
sequenceDiagram
    participant main
    participant Reg as QmlSingletonRegistry
    participant PL as ProviderLoader
    participant MSP as MediaServerProvider
    participant RP as RendererProvider
    participant SP as UPnPAV::ServiceProvider

    main->>main: register QML types, create OnlineLookup + ArtworkImageProvider
    main->>Reg: load MainWindow.qml (creates singleton)
    Reg->>PL: MediaSourceModel loads plugins from DEFAULT_PROVIDER_DIR
    PL->>MSP: init()
    MSP->>SP: search for MediaServers
    Reg->>RP: create with JsonRendererStore (renderers.json)
    RP->>RP: restore remembered Renderers as Offline
    RP->>SP: search for MediaRenderers
    SP-->>MSP: serviceConnected → sourceAdded
    SP-->>RP: serviceConnected → Renderer Online
```

### Browsing a Source

The user picks a Source in the Library → `MediaSourceModel` makes it the Active Source → `MediaItemModel`
navigates it. Opening a Container calls `Source::browsePage()` for the first page; scrolling to the end triggers
`fetchMore` for the next page. Going back re-browses the parent up to the loaded count and restores the scroll
position (ADR 0001). The `MediaServerSource` turns each page request into a ContentDirectory `Browse` SOAP call.

### Playing and the Queue

Tapping a Playable appends it to the Queue and plays it. The Queue sends only the Current Entry to the Active
Renderer (AVTransport `SetAVTransportURI` + `Play`). The Renderer's state comes back through UPnP events
(`LastChange`) and, for the position, a 1 s poll. When the Renderer reports Stopped with the Current Entry still
as Current Track and the position within 3 s of the end, the Queue advances to the next entry (ADR 0003). The Now Playing screen always shows what the Renderer reports, even if another controller
started it (ADR 0002). Changing the Active Renderer while the Queue is Running Hands Over: the old Renderer is
stopped and the new one continues at the last known position.

### Artwork

QML `Artwork` items show the Artwork URL delivered by the Source or Renderer. Without one, they request
`image://artwork/?artist=…&album=…`; `ArtworkImageProvider` asks `OnlineLookup`, which answers from its memory or
queries MusicBrainz and the Cover Art Archive. Without a result the image fails and the QML shows its placeholder.

## Testing

- Every library has a `test/` directory with Qt Test classes named `<Unit>Should` (e.g. `QueueShould`,
  `MediaServerSourceShould`); QML components are tested with Qt Quick Test (`shell/test/*Should.qml`).
- External boundaries are replaced by doubles: `upnpav_test_helper` (SOAP, events, discovery, devices, clock),
  `multimedia_test_helper` (Providers, Sources, Renderer store), `artwork/test` (HTTP backend, scheduler).
- Run with `cmake --preset debug && cmake --build --preset debug && QT_QPA_PLATFORM=offscreen ctest --preset test`.

## Quality and CI

- GitHub Actions build and test every commit of a pull request, and run clang-tidy and clazy on the changed files.
- `pre-commit` hooks (enabled with `ENABLE_PRECOMMIT=ON`, on by default in the `debug` preset) add and check the
  REUSE license headers and format QML; `format.sh` applies clang-format.
- API documentation is generated with Doxygen and published to
  [mflorianw.github.io/blabby](https://mflorianw.github.io/blabby).
