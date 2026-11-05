This tutorial walks through writing a new **Provider**: a plugin that brings a new kind of **Source** into Blabby,
such as a USB stick, a NAS share or a list of internet radio stations. The shell never needs to change: it loads
every Provider plugin it finds at startup and shows their Sources in the Library.

As the running example we build a **Web Radio** Provider with one Source. Its root lists a Container per genre, and
each genre lists radio stations as Playables. The complete example compiles against the current `multimedia`
headers and was checked by loading it through `Multimedia::ProviderLoader`.

See [[Architecture]] for where Providers sit in the big picture and the glossary
([`CONTEXT.md`](https://github.com/mFlorianW/blabby/blob/main/CONTEXT.md)) for the terms.

## How it fits together

```mermaid
classDiagram
    direction LR
    class Provider {
        <<Multimedia, plugin interface>>
        +name() / version()
        +init() bool
        +sources() MediaSources
        sourceAdded(source)
        sourceRemoved(source)
    }
    class Source {
        <<Multimedia>>
        +sourceName() / iconUrl()
        +mediaItems() Items
        +navigateTo(path) / navigateBack()
        +loadMore()
        +browsePage(path, startIndex) PendingPage
        #navigate(path, minimumItemCount)
        navigationFinished(path)
        navigationFailed(path)
    }
    class Item {
        <<Multimedia, value type>>
        type: Container | Playable
        mainText, secondaryText
        path, playUrl, artworkUrl
        album, albumArtist, duration
        supportedTypes: UPnPAV::Protocol
    }
    Provider "1" --> "0..*" Source : offers
    Source "1" --> "*" Item : current Container
    WebRadioProvider --|> Provider
    WebRadioSource --|> Source
```

1. At startup `Shell::MediaSourceModel` uses `Multimedia::ProviderLoader` to load every shared library in the
   provider directory (`<install prefix>/lib/blabby/plugins`). A library that is a Qt plugin implementing
   `org.blabby.Provider` becomes a `Multimedia::Provider`; anything else is skipped with a warning.
2. The shell connects to `sourceAdded` / `sourceRemoved` and **then** calls `init()`. If `init()` returns `true`,
   it takes the current `sources()`.
3. When the user picks a Source in the Library it becomes the **Active Source**. The Library shows its
   `mediaItems()`, opens Containers with `navigateTo(item.path())`, goes back with `navigateBack()`, and asks for
   more Items with `loadMore()` while `canLoadMore()` is true.
4. When the user adds a whole Container to the **Queue**, the Queue reads it page by page through `browsePage()`,
   without changing what the Library shows.
5. When the user plays a Playable, the **Active Renderer** gets the Item's `playUrl()`, but only if one of the Item's
   `supportedTypes()` matches a protocol the Renderer supports.

## 1. Lay out the plugin

Providers live under `providers/`, one directory each, laid out like the other libraries:

```
providers/
├── CMakeLists.txt            add_subdirectory(web_radio)
└── web_radio/
    ├── CMakeLists.txt        project, dependencies, src/ and test/
    ├── src/
    │   ├── CMakeLists.txt
    │   ├── WebRadioProvider.hpp / .cpp
    │   ├── WebRadioSource.hpp / .cpp
    │   ├── icons/radio.svg
    │   └── private/LoggingCategories.hpp / .cpp
    └── test/
        ├── CMakeLists.txt
        └── WebRadioSourceShould.hpp / .cpp
```

Every file needs a REUSE license header (`SPDX-FileCopyrightText` and `SPDX-License-Identifier`); the pre-commit
hooks add and check them.

## 2. Implement the Provider

The Provider is the plugin entry point. It needs the three Qt plugin macros. The IID must be exactly
`org.blabby.Provider`, otherwise `ProviderLoader` won't recognise the library:

```cpp
// WebRadioProvider.hpp
#pragma once

#include "Provider.hpp"
#include "blabbywebradioprovider_export.h"

namespace Provider::WebRadio
{

/**
 * The WebRadioProvider offers a single Source with a fixed list of internet radio stations.
 */
class BLABBYWEBRADIOPROVIDER_EXPORT Provider : public Multimedia::Provider
{
    Q_OBJECT
    Q_INTERFACES(Multimedia::Provider)
    Q_PLUGIN_METADATA(IID "org.blabby.Provider")

public:
    Provider();
    ~Provider() override;
    Q_DISABLE_COPY_MOVE(Provider)

    bool init() noexcept override;
    Multimedia::MediaSources sources() const noexcept override;

private:
    std::shared_ptr<Multimedia::Source> mSource;
};

} // namespace Provider::WebRadio
```

```cpp
// WebRadioProvider.cpp
#include "WebRadioProvider.hpp"
#include "WebRadioSource.hpp"

namespace Provider::WebRadio
{

Provider::Provider()
    : Multimedia::Provider{QStringLiteral("WebRadioProvider"),
                           Multimedia::ProviderVersion{.major = 0, .minor = 1, .patch = 0}}
{
}

Provider::~Provider() = default;

bool Provider::init() noexcept
{
    // A Provider whose Sources come and go (network devices, USB sticks) starts watching for them here and emits
    // sourceAdded / sourceRemoved. This one has a single Source that is always there.
    mSource = std::make_shared<Source>();
    return true;
}

Multimedia::MediaSources Provider::sources() const noexcept
{
    return mSource != nullptr ? Multimedia::MediaSources{mSource} : Multimedia::MediaSources{};
}

} // namespace Provider::WebRadio
```

Notes:

- **The constructor must take no arguments**, because `QPluginLoader` creates the instance. To make the Provider
  testable, give each constructor parameter a default value, as `Provider::MediaServer::Provider` does with its
  `ServiceProviderFactory` and `MediaServerFactory`. Production then uses the real factories and tests pass doubles.
- **Do the work in `init()`, not in the constructor.** The shell connects to the signals before it calls `init()`,
  so Sources announced during `init()` are not lost.
- **Sources that appear and disappear at runtime:** emit `sourceAdded(source)` when one appears and
  `sourceRemoved(source)` when it goes away, and keep `sources()` in sync with that. If the removed Source is the
  Active Source, the Library tells the user and goes back to having no Active Source. Look at
  `MediaServerProvider::onServiceConnected` / `onServiceDisconnected` for a real example.

## 3. Implement the Source

A Source is a browsable tree of Items addressed by **Path**. The Source defines the Path format. Blabby only
passes back the `path()` of a Container Item the user opened. Here, `"/"` is the root and `"/<genre>"` is a genre.

```cpp
// WebRadioSource.hpp
#pragma once

#include "Source.hpp"

namespace Provider::WebRadio
{

/**
 * The Source of the WebRadioProvider. The root lists one Container per genre, a genre lists its stations.
 * Paths: "/" is the root, "/<genre>" a genre.
 */
class Source final : public Multimedia::Source
{
    Q_OBJECT

public:
    Source();
    ~Source() override;
    Q_DISABLE_COPY_MOVE(Source)

    std::unique_ptr<Multimedia::PendingPage> browsePage(QString const& path, qsizetype startIndex) noexcept override;

protected:
    void navigate(QString const& path, qsizetype minimumItemCount) noexcept override;
};

} // namespace Provider::WebRadio
```

```cpp
// WebRadioSource.cpp
#include "WebRadioSource.hpp"
#include <optional>

namespace Provider::WebRadio
{

namespace
{

struct Station
{
    QString genre;
    QString name;
    QString streamUrl;
};

QList<Station> const& stations()
{
    static auto const list = QList<Station>{
        {.genre = QStringLiteral("jazz"), .name = QStringLiteral("Jazz Radio"),
         .streamUrl = QStringLiteral("http://radio.example.com/jazz.mp3")},
        {.genre = QStringLiteral("rock"), .name = QStringLiteral("Rock Radio"),
         .streamUrl = QStringLiteral("http://radio.example.com/rock.mp3")},
    };
    return list;
}

/**
 * Gives the Items at the path, or nothing when the path doesn't exist.
 */
std::optional<Multimedia::Items> itemsAt(QString const& path)
{
    auto items = Multimedia::Items{};
    if (path == QStringLiteral("/")) {
        auto genres = QStringList{};
        for (auto const& station : stations()) {
            if (not genres.contains(station.genre)) {
                genres.append(station.genre);
                items.emplace_back(Multimedia::ItemBuilder{}
                                       .withItemType(Multimedia::ItemType::Container)
                                       .withMainText(station.genre)
                                       .withPath(QStringLiteral("/") + station.genre)
                                       .build());
            }
        }
        return items;
    }
    for (auto const& station : stations()) {
        if (path == QStringLiteral("/") + station.genre) {
            items.emplace_back(Multimedia::ItemBuilder{}
                                   .withItemType(Multimedia::ItemType::Playable)
                                   .withMainText(station.name)
                                   .withPlayUrl(station.streamUrl)
                                   // A stream has no duration, so the Queue never advances past it on its own.
                                   .withDuration(std::nullopt)
                                   // A Renderer only plays an Item with a protocol it supports.
                                   .withSupportedTypes({UPnPAV::Protocol{.protocol = QStringLiteral("http-get"),
                                                                         .network = QStringLiteral("*"),
                                                                         .contentFormat = QStringLiteral("audio/mpeg"),
                                                                         .additionalInfo = QStringLiteral("*")}})
                                   .build());
        }
    }
    if (items.isEmpty()) {
        return std::nullopt;
    }
    return items;
}

} // namespace

Source::Source()
    : Multimedia::Source{QStringLiteral("Web Radio"), QStringLiteral("qrc:/webradioprovider/icons/radio.svg")}
{
    // Load the root, so the Library has Items to show and the root is the first entry of the navigation history.
    navigate(QStringLiteral("/"), 0);
}

Source::~Source() = default;

void Source::navigate(QString const& path, qsizetype /*minimumItemCount*/) noexcept
{
    auto items = itemsAt(path);
    if (not items.has_value()) {
        Q_EMIT navigationFailed(path);
        return;
    }
    // Not paged: all Items are loaded at once, so totalItemCount() equals mMediaItems.size() and canLoadMore() is false.
    mMediaItems = std::move(*items);
    setTotalItemCount(mMediaItems.size());
    Q_EMIT navigationFinished(path);
}

std::unique_ptr<Multimedia::PendingPage> Source::browsePage(QString const& path, qsizetype startIndex) noexcept
{
    // Used by the Queue to add a whole Container. The first page holds all Items, the next one is empty and ends it.
    auto page = std::make_unique<Multimedia::PendingPage>();
    auto items = itemsAt(path);
    if (not items.has_value()) {
        page->fail();
    } else if (startIndex == 0) {
        auto const count = items->size();
        page->finish(std::move(*items), count);
    } else {
        page->finish({}, items->size());
    }
    return page;
}

} // namespace Provider::WebRadio
```

### The Source contract

| What | You must | Why |
|------|----------|-----|
| **Root** | Load the root Items yourself, typically by calling `navigate(rootPath, 0)` in the constructor. | Nothing else navigates to the root. A finished navigation is also what puts the root into the navigation history that `navigateBack()` uses. |
| **`navigate(path, minimumItemCount)`** | Replace `mMediaItems`, call `setTotalItemCount()`, then emit `navigationFinished(path)`. On error, leave `mMediaItems` unchanged and emit `navigationFailed(path)`. | The Library and the navigation history react to these signals. Emitting them synchronously (as here) or later, after a network reply, are both fine. |
| **Back navigation** | Nothing. | `navigateBack()` is handled by the base class and calls your `navigate()` with an earlier Path. |
| **`browsePage(path, startIndex)`** | Return a `PendingPage` and `finish(items, total)` or `fail()` it, now or later. An empty page ends the Container. | The Queue uses it to add a whole Container. With the default implementation, adding a Container adds nothing. |
| **Container Items** | Set `ItemType::Container` and a `path` your `navigate()` understands. | The Library passes `item.path()` back to `navigateTo()`. |
| **Playable Items** | Set `ItemType::Playable`, a `playUrl` and at least one `supportedTypes` protocol. | See [Playable Items](#4-make-items-playable). |

### Large Containers: paging

If a Container can hold thousands of Items, deliver it in pages
([ADR 0001](ADR-0001-Paged-Source-Browsing-Without-Cache)):

- In `navigate()`, load only the first page into `mMediaItems`, or as many pages as needed to reach
  `minimumItemCount` (that is how going back restores the scroll position). Report the full size with
  `setTotalItemCount(total)`. `canLoadMore()` then becomes true by itself while
  `mMediaItems.size() < totalItemCount()`.
- Override `loadMore()`: fetch the page that starts at `mMediaItems.size()`, append it, and emit `moreItemsLoaded()`.
  On error, keep the Items and emit `loadingMoreFailed()`; the Library then offers a retry.
- Ignore a `loadMore()` call while a request is still running.
- Do not cache earlier levels. Going back re-browses the parent, so the Library always shows current content.

`Provider::MediaServer::Source` (`providers/media_server/src/MediaServerSource.cpp`) is the reference
implementation, with a page size of 100 that the server may cap.

## 4. Make Items playable

Blabby doesn't play anything itself. It hands the Item's `playUrl()` to a UPnP **Renderer** on the network, so:

- **The `playUrl` must be reachable by the Renderer over the network**, usually as `http://…`. A `file://` path or a
  `localhost` URL doesn't work, because the Renderer is a different device. A Provider for local files (e.g. a USB
  stick) therefore has to serve them over HTTP on the Pi's LAN address. The `Blabby::Http` server library is a
  starting point for that.
- **`supportedTypes()` must match the Renderer.** `Renderer::playback()` refuses an Item unless one of its
  `UPnPAV::Protocol`s matches one of the Renderer's sink protocols. The fields are `protocol:network:contentFormat:additionalInfo`,
  and `*` matches anything. For an HTTP file use `http-get:*:<mime type>:*`, e.g. `audio/mpeg` or `audio/flac`.
  `UPnPAV::Protocol::create("http-get:*:audio/flac:*")` parses the string form.
- **`duration` drives the Queue.** The Queue advances when the Renderer stops close to the end of the Current
  Entry ([ADR 0003](ADR-0003-Blabby-Advances-The-Queue)). Without a duration (streams) the Queue stays on the
  entry.
- **`album` / `albumArtist`** enable the online Artwork lookup when you have no `artworkUrl`. **`secondaryText`** is
  shown as the artist line on the tiles.

## 5. Build and install the plugin

`providers/web_radio/CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.22)

project(BlabbyWebRadioProvider
    VERSION 0.1.0
    DESCRIPTION "Blabby Provider for internet radio stations"
    LANGUAGES CXX)

set(CMAKE_CXX_VISIBILITY_PRESET hidden)
set(CMAKE_VISIBILITY_INLINES_HIDDEN yes)

include(GNUInstallDirs)

find_package(Qt6 6.5 REQUIRED COMPONENTS Core)

add_subdirectory(src)

if(ENABLE_TEST)
    add_subdirectory(test)
endif()
```

`providers/web_radio/src/CMakeLists.txt`:

```cmake
add_library(${PROJECT_NAME} SHARED)
add_library(Blabby::WebRadioProvider ALIAS ${PROJECT_NAME})
generate_export_header(${PROJECT_NAME})

target_sources(${PROJECT_NAME}
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/WebRadioProvider.cpp
        ${CMAKE_CURRENT_SOURCE_DIR}/WebRadioProvider.hpp
        ${CMAKE_CURRENT_SOURCE_DIR}/WebRadioSource.cpp
        ${CMAKE_CURRENT_SOURCE_DIR}/WebRadioSource.hpp
        ${CMAKE_CURRENT_SOURCE_DIR}/private/LoggingCategories.cpp
        ${CMAKE_CURRENT_SOURCE_DIR}/private/LoggingCategories.hpp
)

target_link_libraries(${PROJECT_NAME}
    PUBLIC
        Qt6::Core
        Blabby::Multimedia
)

target_include_directories(${PROJECT_NAME}
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}>
)

qt_add_resources(${PROJECT_NAME} "webradioprovider"
    PREFIX "/webradioprovider"
    FILES
        icons/radio.svg
)

install(TARGETS ${PROJECT_NAME}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}/blabby/plugins
)
```

- `generate_export_header` produces `blabbywebradioprovider_export.h` with `BLABBYWEBRADIOPROVIDER_EXPORT`.
  Symbols are hidden by default; export the Provider class like the other libraries do, so tests can link to it.
- The icon is compiled in as a Qt resource; the Source's `iconUrl` refers to it as
  `qrc:/webradioprovider/icons/radio.svg`.
- Add `add_subdirectory(web_radio)` to `providers/CMakeLists.txt`.

The shell only loads plugins from the **install** directory (`DEFAULT_PROVIDER_DIR` =
`<prefix>/lib/blabby/plugins`, compiled in), so install before you run the app:

```sh
cmake --preset debug
cmake --build --preset debug
cmake --install build            # puts the plugin into build/install/lib/blabby/plugins
build/install/bin/blabby
```

If your Source doesn't show up, run with `QT_LOGGING_RULES="*.debug=true"`. `ProviderLoader` logs every file it
looks at and why a library was rejected, e.g. a missing `Q_PLUGIN_METADATA` or a wrong IID.

## 6. Test it

Test the Provider and the Source directly with Qt Test, in classes named `<Unit>Should`. You don't need the
plugin loader or the UI for this. Replace anything external (network, devices, file system, clock) with doubles
injected through the constructor; `upnpav_test_helper` and `multimedia_test_helper` already have many.

```cpp
// WebRadioSourceShould.cpp
#include "WebRadioSourceShould.hpp"
#include "WebRadioSource.hpp"
#include <QSignalSpy>
#include <QTest>

namespace Provider::WebRadio
{

void SourceShould::list_the_genres_at_the_root()
{
    auto source = Source{};

    QCOMPARE(source.mediaItems().size(), qsizetype{2});
    QCOMPARE(source.mediaItems().at(0).type(), Multimedia::ItemType::Container);
}

void SourceShould::list_the_stations_of_an_opened_genre()
{
    auto source = Source{};
    auto spy = QSignalSpy{&source, &Multimedia::Source::navigationFinished};

    source.navigateTo(QStringLiteral("/jazz"));

    QCOMPARE(spy.size(), 1);
    QCOMPARE(source.mediaItems().at(0).playUrl(), QStringLiteral("http://radio.example.com/jazz.mp3"));
}

void SourceShould::fail_to_navigate_to_an_unknown_path()
{
    auto source = Source{};
    auto spy = QSignalSpy{&source, &Multimedia::Source::navigationFailed};

    source.navigateTo(QStringLiteral("/nope"));

    QCOMPARE(spy.size(), 1);
    QCOMPARE(source.mediaItems().size(), qsizetype{2});
}

} // namespace Provider::WebRadio

QTEST_MAIN(Provider::WebRadio::SourceShould)
```

```cmake
# providers/web_radio/test/CMakeLists.txt
find_package(Qt6 6.5 REQUIRED COMPONENTS Test)

add_executable(test_provider_webradiosource)
target_sources(test_provider_webradiosource
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/WebRadioSourceShould.cpp
        ${CMAKE_CURRENT_SOURCE_DIR}/WebRadioSourceShould.hpp
)
target_link_libraries(test_provider_webradiosource
    PRIVATE
        Qt6::Test
        Blabby::WebRadioProvider
)
add_test(test_provider_webradiosource ${EXECUTABLE_OUTPUT_PATH}/test_provider_webradiosource)
```

```sh
QT_QPA_PLATFORM=offscreen ctest --preset test -R webradio
```

Things worth a test in a real Provider:

- `sourceAdded` / `sourceRemoved` are emitted when the underlying thing appears or disappears, and `sources()`
  matches (see `MediaServerProviderShould`).
- Navigation fills the Items, and a failing navigation leaves them untouched.
- Paging: `canLoadMore()`, `loadMore()` appending, `loadingMoreFailed()`, and `minimumItemCount` on navigation
  (see `MediaServerSourceShould`).
- `browsePage()` finishes and fails as expected.
- The Item fields (type, path, `playUrl`, `supportedTypes`, duration, album) are mapped correctly.

## Checklist

- [ ] Provider has `Q_OBJECT`, `Q_INTERFACES(Multimedia::Provider)` and `Q_PLUGIN_METADATA(IID "org.blabby.Provider")`.
- [ ] Constructor takes no arguments, or only arguments with default values.
- [ ] Work starts in `init()`; `sourceAdded` / `sourceRemoved` are kept in sync with `sources()`.
- [ ] Source loads its root itself and emits `navigationFinished` / `navigationFailed` for every navigation.
- [ ] Large Containers are paged (`setTotalItemCount`, `loadMore`) and nothing is cached.
- [ ] `browsePage()` is implemented, so Containers can be added to the Queue.
- [ ] Playables have a `playUrl` the Renderer can reach and matching `supportedTypes`.
- [ ] Plugin installs to `${CMAKE_INSTALL_LIBDIR}/blabby/plugins`; `add_subdirectory` added in `providers/`.
- [ ] Tests under `test/`, license headers present, code formatted.
