# Music Bloinker

A rewrite of music-yoinker in [Blood](https://github.com/anomalyco/blood). It keeps what works and leaves out what does not. Much of the code is generated at compile time. Search NetEase Cloud Music (through a hosted NeteaseCloudMusicApi) and Qobuz (through [ARCOD](https://arcod.xyz)), queue tracks or whole albums, and get tagged files in `Artist/Album/01.02 - Title.flac`.

## Run

Needs Blood 0.0.25, Clang 16+ and ffmpeg.

```sh
cp example.env .env   # set NETEASE_SOURCES, QOBUZ_DL_SOURCES or both
blood run             # http://localhost:8080
blood test
```

Besides search there is:

- **Player**: previews play straight from the source and go on while you browse.
- **Discover**: new music based on your public ListenBrainz history. It needs your username there.
- **Import**: finds the songs of a Spotify playlist, from a CSV file made with [Exportify](https://exportify.app).
- **Log**: what happened since the start.

Albums open in a popup over the page you are on; `/albums/{id}` also works as a page of its own, for a new tab or a bookmark.

An artist's page has a *Similar artists* tab: up to 20 artists that people on ListenBrainz play together with that artist, as far as your sources have them. It needs no account.

Lists, suggestions and the queue live in memory, so a restart clears them.

## Login

Without settings there is no login. To put one in front of everything, make a client at an OpenID Connect provider (Pocket ID, Authentik, Keycloak) with the callback address `{AUTH_URL}/api/auth/callback/oidc`, and set all five:

| Setting | |
|---|---|
| `AUTH_URL` | where you open Bloinker, such as `https://music.example.com` |
| `AUTH_SECRET` | signs the sessions: `openssl rand -base64 32` |
| `AUTH_OIDC_ISSUER` | the address of the provider |
| `AUTH_OIDC_CLIENT_ID`, `AUTH_OIDC_CLIENT_SECRET` | from the provider |

These are the names and the callback address of music-yoinker, so its settings work here too. If one is missing, Bloinker does not start.

Everyone the provider lets through gets in. A session lasts 30 days; a new `AUTH_SECRET` ends them all.

## Complete the tags of an existing library

```sh
blood run -- refresh           # only tells what it would do
blood run -- refresh --write
```

This adds missing tags and covers to files in `Artist/Album` folders. It never changes a tag that is there, and leaves albums alone that no source has.

## Good to know

With both sources set, a search shows Qobuz first, marked as such, then NetEase. ARCOD allows 40 requests a minute, so Discover, Import and `refresh` only ask it for what NetEase does not have. Downloading from ARCOD takes an account there: set `QOBUZ_DL_EMAIL` and `QOBUZ_DL_PASSWORD`.

Tracks without a lossless version are not downloaded. The server only listens on this machine, so to reach it from elsewhere, put a reverse proxy with HTTPS in front and set the login.

## Where the code is generated

| You write | The compiler writes | File |
|---|---|---|
| `@bloinker.Template(text: "{artist}/{album}/...")` | the string building; an unknown `{field}` fails `blood check` | `meta/template.blood` |
| `@derive(View)` on a struct | its HTML: elements, links and buttons, with every value escaped | `meta/view.blood` |
| `@derive(Csv)` on a struct | reading it from a CSV row, by column | `meta/csv.blood` |
| `@derive(EnvNames)` on the settings | the environment variable of each field | `meta/env_names.blood` |
| `service Netease`, `Qobuz`, `MusicBrainz`, `ListenBrainz` | HTTP clients, and routers that fake them in tests | `netease.blood`, `qobuz.blood`, `musicbrainz.blood`, `listenbrainz.blood` |
| `service Api` | our router, parameter parsing and a client | `api.blood` |

The first four derivers are part of this project. The others come from Blood's `http` package. To see generated code, run `blood show --expanded bloinker.Album`.

## The page

`model.blood` says how each struct looks, `page.blood` holds the frame and the JavaScript for the buttons, `style.blood` how it all looks and moves. To show another field, add it to the struct:

```
@bloinker.View(role: "clock") pub duration: u64 = 0
```

Roles are `text`, `cover`, `clock`, `flag`, `barcode`, `view` (a struct in a struct), `input`, `choice` and `skip`. An unknown role, a link to a missing field or a cover that is not text fails `blood check`.

## Not included

Tidal and Lucida.
