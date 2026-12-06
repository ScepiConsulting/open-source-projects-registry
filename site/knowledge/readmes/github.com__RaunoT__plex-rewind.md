<img src="src/assets/rewindarr.svg" alt="" width="96" height="96">

# Rewindarr (formerly plex-rewind)

[![Rewindarr release status](https://img.shields.io/github/actions/workflow/status/RaunoT/rewindarr/release.yml?label=Release)](https://github.com/RaunoT/rewindarr/actions/workflows/release.yml)
[<img src="https://img.shields.io/github/v/release/RaunoT/rewindarr?label=latest" alt="Rewindarr latest release">](https://github.com/RaunoT/rewindarr/releases)
[![Rewindarr pre-release status](https://img.shields.io/github/actions/workflow/status/RaunoT/rewindarr/pre-release.yml?include_prereleases=true&label=Pre-release)](https://github.com/RaunoT/rewindarr/actions/workflows/pre-release.yml)
[<img src="https://img.shields.io/github/v/release/RaunoT/rewindarr?include_prereleases&label=develop" alt="Rewindarr develop release">](https://github.com/RaunoT/rewindarr/releases)
[![Rewindarr downloads](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FRaunoT%2Frewindarr%2Fbadges%2Fdownloads.json)](https://github.com/RaunoT/rewindarr/pkgs/container/rewindarr)

A rewind for your media server, inspired by the likes of [Spotify Wrapped](https://www.spotify.com/us/wrapped).

Present [Plex](https://plex.tv) and [Jellyfin](https://jellyfin.org) user statistics and habits in a beautiful and organized manner, using data from [Tautulli](https://tautulli.com) or [Tracearr](https://github.com/connorgallopo/Tracearr), and [Seerr](https://seerr.dev). You can also disable the Rewind functionality and just use it as an easily sharable Dashboard for your users, or the other way round: when Rewind is all your users can see, they go straight to it, while pages set to admins only stay yours!

| Media server | Statistics from      |
| ------------ | -------------------- |
| Plex         | Tautulli or Tracearr |
| Jellyfin     | Tracearr             |

With Tracearr, plays on more than one server can count together, Plex and Jellyfin mixed. Pick the other servers in the connection settings. Sign-in, users, libraries and links stay the main server's, so link each person's accounts in Tracearr for their plays to add up.

## Features

- 📱 Fully responsive - viewable, usable & enjoyable on desktop, tablet or mobile.
- 🔄 Fully dynamic - the data you're viewing will always be the latest available.
- 🎭 Anonymization - anonymize user info for enhanced privacy.
- 📆 Rewind - lets your users step through stories of their statistics and habits for a (customizable) time period, with a viewing personality and a summary to save as an image.
- 👀 Dashboard - provides an easily glanceable overview of activity on your server for all your libraries, personalized or general.
- ⚡ Activity - see what's happening on your server in real time.
- 🕘 History - browse and search past plays and requests, with binges grouped together.
- ✉️ Email - send users their Rewind, and a weekly or monthly newsletter with their own and the server's stats.
- 📊 Fuelled by data from [Tautulli](https://tautulli.com) or [Tracearr](https://github.com/connorgallopo/Tracearr) - the backbone responsible for the heavy lifting regarding statistics.
- 🔗 Integrates with [Seerr](https://seerr.dev) - show request breakdowns and totals and display request buttons next to deleted fan-favorite media items.
- 🍅 Ratings from TMDB, IMDb and Rotten Tomatoes.
- 🔐 Log in with Plex or Jellyfin - secure login and session management with the account you already use for your media server.
- 🚀 PWA support - installable on mobile devices and desktops.
- 🐳 Easy deployment - run the application in a containerized environment with [Docker](https://www.docker.com).
- 🌐 Multi-language support - currently supporting English (UK and US), Estonian, French, German, Italian, Spanish and Polish. See [translations](#translations) for more information.

Keep an eye on the [issues page](https://github.com/RaunoT/rewindarr/issues) to see what new features have already been requested or to make your own request!

## Preview

![Home](.github/screenshots/home.webp 'Home')

![Dashboard](.github/screenshots/dashboard.webp 'Dashboard')

![Rewind](.github/screenshots/rewind.webp 'Rewind')

## Getting started

1. Create a `docker-compose.yml` in your location of choice and run `docker compose up -d`. The app will be available at `http://localhost:8383`.

```yml
services:
  rewindarr:
    image: ghcr.io/raunot/rewindarr:latest # :develop for the latest development version
    container_name: rewindarr
    environment:
      - TZ=Europe/London # (optional) your timezone, used for finish times. Rewind's viewing habits use each viewer's own.
      # - PUID=1000 # (optional) user ID the app runs as and gives ./config to, defaults to 1000. `id -u` shows yours
      # - PGID=1000 # (optional) group ID the app runs as and gives ./config to, defaults to 1000. `id -g` shows yours
      # - NEXT_PUBLIC_SITE_URL=https://rewind.example.com # (optional) the address you open it at, only needed if signing in sends you to the wrong one
      # - NEXTAUTH_SECRET=your-secret # (optional) secret for signing logins, defaults to one created in config/auth-secret
    volumes:
      - ./config:/app/config
    ports:
      - 8383:8383
    restart: unless-stopped
```

> _NOTE: Rewindarr builds its statistics from the play history, which it reads once and saves to `config/play-history.json.gz`. After that, only the newest plays are read again, even across restarts. The read starts when Rewindarr starts, and its progress is shown in the connection settings. Tautulli is read 5,000 plays at a time, which usually takes seconds. Tracearr is read 100 plays at a time, one request after another, and allows 240 requests a minute by default, so the first read of 100,000 plays takes about 5 minutes. For Tracearr histories over 50,000 plays, set its API rate limit (Settings → Data → API, restart required) to 1,200. A higher value doesn't make it faster, as each request waits for the previous one, and on modest hardware 600 puts less load on Tracearr._

For those that need it, a simple status page is also available at `/api/status`.

### Updating

Run `docker compose pull` and then `docker compose up -d`. Older versions ran as root, so `./config` may be owned by root. The container fixes that on start and then runs as `PUID` and `PGID`; set `PUID=0` to keep running as root.

## Translations

The application follows the browser's language when it's one of the supported ones, and falls back to UK English otherwise. A language picked from the language menu takes precedence over the browser's.

To help translate the application to your language, create a new `<language-code>.json` in the `messages` directory and translate the strings, using `en-GB.json` as a reference. Add the code to `LOCALES` in `src/utils/constants.ts`, then create a pull request for review. See [CONTRIBUTING.md](CONTRIBUTING.md) for the setup.

## Donate

If you like this project and wish to support it, you can do so on [GitHub Sponsors](https://github.com/sponsors/RaunoT) or [Buy Me a Coffee](https://buymeacoffee.com/fr9lzfrhdh). Thank you! ❤️

### Supporters

- NAS Assist
- surlybuddhist

## Star History

<a href="https://www.star-history.com/#RaunoT/rewindarr&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=RaunoT/rewindarr&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=RaunoT/rewindarr&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=RaunoT/rewindarr&type=date&legend=top-left" />
 </picture>
</a>
