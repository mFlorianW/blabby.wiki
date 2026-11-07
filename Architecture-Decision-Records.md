Architecture Decision Records (ADRs) capture decisions that shaped Blabby and are hard to see from the code alone: what
was decided, which options were considered, and what consequences were accepted.

The ADRs live here in the wiki, which is the only place they are kept and maintained. The terms they use (Source, Container, Renderer, Queue, Current Entry, …) are defined in the
[glossary](https://github.com/mFlorianW/blabby/blob/main/CONTEXT.md), see also [Architecture → Domain language](Architecture#domain-language).

| # | Decision | Area |
|---|----------|------|
| [0001](ADR-0001-Paged-Source-Browsing-Without-Cache) | Source browsing is paged and re-fetched, not cached | Browsing media |
| [0002](ADR-0002-Playing-Screen-Reflects-The-Renderer) | The Playing screen reflects the Renderer; previous and next belong to Blabby's Queue | Playing media |
| [0003](ADR-0003-Blabby-Advances-The-Queue) | Blabby advances the Queue itself, one Playable at a time | Queue |
| [0004](ADR-0004-Looked-Up-Artwork-Is-Cached-On-Disk) | Looked-up Artwork is cached on disk | Artwork |
| [0005](ADR-0005-Providers-Describe-Their-Settings-Declaratively) | Providers describe their settings declaratively | Settings |

## Summary

### [[ADR 0001: Paged Source browsing without cache|ADR 0001 Paged Source Browsing Without Cache]]

MediaServers cap large Browse responses and a Container can hold thousands of Items, so a Source delivers a Container
page by page as the user scrolls. Going back up re-browses the parent up to the number of loaded Items and restores
the scroll position instead of caching earlier levels.

- **Rejected:** fetch everything before showing (blocks on huge Containers); cache each level (Paths would become
  cached Item lists, content could go stale).
- **Accepted consequences:** a later page can fail after earlier ones succeeded, the Library keeps what it has and
  offers a retry; if a Container changes between pages, the latest total wins and a rare duplicate or missing Item is
  accepted.
- **In the code:** `Multimedia::Source::browsePage` / `PendingPage`, `Multimedia::NavigationStack`,
  `Shell::MediaItemModel` (`canFetchMore` / `fetchMore`).

### [[ADR 0002: Playing screen reflects the Renderer|ADR 0002 Playing Screen Reflects The Renderer]]

A Renderer is shared on the network, so the Playing screen shows the Current Track as the Active Renderer reports
it, whoever started it. Previous and next are not sent to the Renderer's AVTransport `Next`/`Previous`, because most
Renderers only get a single URI; stepping between tracks belongs to Blabby's Queue.

- **Rejected:** show only what Blabby started (wrong once another controller is used); wire previous/next to
  AVTransport (fails on most Renderers).
- **Accepted consequences:** Current Track and position are read from the Renderer; position is polled every second
  while Playing, since UPnP does not event it.
- **In the code:** `Shell::ActiveRendererController`, `Multimedia::Renderer`, `NowPlayingView.qml`.

### [[ADR 0003: Blabby advances the Queue|ADR 0003 Blabby Advances The Queue]]

Blabby gives the Active Renderer only the Current Entry and sends the next one itself once the Renderer finished,
instead of pre-loading with the optional `SetNextAVTransportURI`. "Finished" means: the Renderer reports Stopped,
its Current Track is still the Current Entry, and the last known position was close to the end.

- **Rejected:** pre-load with `SetNextAVTransportURI` (only on some Renderers); pre-load where supported and advance
  otherwise (two code paths from the start).
- **Accepted consequences:** a short gap between Playables; the Queue only advances while Blabby runs; a stop on the
  device means stop; a stream without duration never finishes on its own; a Playable the Renderer refuses is skipped.
  Pre-loading can be added later.
- **In the code:** `Multimedia::Queue` (end detection within 3 s of the duration, matched by URI),
  `Shell::QueueModel`.

### [[ADR 0004: Looked-up Artwork is cached on disk|ADR 0004 Looked Up Artwork Is Cached On Disk]]

When a Source supplies no Artwork for an album, Blabby looks it up on MusicBrainz and the Cover Art Archive and keeps
the images on disk across restarts, because the lookup is slow, rate-limited to one request per second, depends on a
third party, and an album's Artwork practically never changes.

- **Rejected:** no cache (every restart and scroll repeats rate-limited lookups); in-memory cache only (every restart
  starts the slow lookups over).
- **Accepted consequences:** images are scaled down before writing; "no Artwork found" is only remembered while
  Blabby runs; the cache is capped at about 100 MB and evicts the least recently shown Artwork, tracked by file
  modification time.
- **In the code:** `Artwork::OnlineLookup`, `Artwork::DiskCache`, `Artwork::MusicBrainzService`.

### [[ADR 0005: Providers describe their settings declaratively|ADR 0005 Providers Describe Their Settings Declaratively]]

A Provider describes its settings as a typed list (switch, choice, number, text, action) that the shell draws with
its own controls. Providers ship no QML, so every settings page looks the same, plugins don't depend on the shell's
QML components, and settings can be tested without a UI.

- **Rejected:** plugin-supplied QML (couples every plugin to the shell's styling); declarative with a QML escape hatch
  (deferred until a real Provider needs it).
- **In the code:** `Multimedia::ProviderSetting`, `Multimedia::Provider::settings` / `setSettingValue` /
  `triggerAction`, `Shell::SettingsModel`.

## Writing a new ADR

1. Add a page `ADR-NNNN-Title-Case-Slug`, using the next free number. Its title is
   `# ADR NNNN: <the decision>`, its first paragraph states the decision and why, followed by `## Considered Options`
   and, where useful, `## Consequences`. End it with `_Back to [[Architecture Decision Records]]._`
2. Add a row to the table above and a short summary below it.
3. Add the page to the sidebar (`_Sidebar.md`).

Use the glossary terms from `CONTEXT.md`. To change a decision, edit its page; to replace it, add a new ADR and mark
the old one as `Superseded by ADR NNNN` at the top.
