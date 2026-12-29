# Portal Page

A configurable portal/start page with links organized by categories, RSS feed integration, and dark mode support.

## Features

- **YAML Configuration** - Easy configuration via `config/links.yaml`
- **Dark Mode** - Toggle with system preference detection
- **RSS Feed** - Display latest news from any RSS feed
- **Custom Icons** - 40+ built-in icons including country flags
- **Responsive Design** - Works on desktop and mobile
- **Docker Ready** - Deploy with Docker Compose

## Quick Start

### Local Development

```bash
npx serve
```

Open http://localhost:3000

### Docker

```bash
docker compose up -d
```

Open http://localhost

## Configuration

On portal.vmcv.at the welcome text, categories and links are edited on https://admin.vmcv.at (page "Portal", permission required). Every save puts the previous version into `config/.backups/` and replaces `config/links.yaml` as a whole; comments below the file header are dropped. `config/`, `config/.backups/` and `links.yaml` belong to uid 1000 for this.

All other settings, and other installations: edit `config/links.yaml`:

```yaml
# Site settings
site_name: "My Portal"
logo: "https://example.com/logo.png"
favicon: "https://example.com/favicon.ico"
message: "Welcome to my portal!"

# RSS Feed (sidebar)
rss_feed: "https://example.com/feed.xml"
rss_items: 5

# Link categories
categories:
  - name: "Work"
    links:
      - title: "Email"
        url: "https://mail.example.com"
        icon: "mail"
      - title: "Calendar"
        url: "https://calendar.example.com"
        icon: "calendar"

  - name: "News"
    rss_feed: "https://news.example.com/rss"
    rss_items: 5
    rss_icon: "rss"
```

### Contact Form for Wrong/Missing Entries

The page includes a built-in contact form for reporting wrong or missing entries.

- Copy `report.env.example` to `report.env` and set `REPORT_TO` (recipient). `report.env` is gitignored, the address never reaches the browser.
- The form posts to `/api/report` (`api/report.php`, PHP-FPM container), which sends via the `mailrelay` SMTP container.
- Server-side bot protection: honeypot field, minimum fill time, 3 reports per IP per 10 minutes.
- The form lives on `melden.html`; the info popup (ⓘ on each link card) links there with the link prefilled.

### Couleur Icons

`icon: "couleur-rot-weiss-gold"` draws 2-4 horizontal stripes, top to bottom. Colour names come from the palette of the fraternity directory (`/workspace/vmcv-alleverbindungen/verbindungen.yaml`, key `farbpalette`), exported to `public/farbpalette.json` by `node tools/farbpalette.js`. Rerun it when the directory gets new colours. Unknown names are used as CSS colours. Take the colours of a fraternity from `farben.burschen` in the directory.

### Link Check (status dot, "Neu", info popup)

The `linkcheck` container runs `api/check-links.php` hourly. It checks every `url:` in `config/links.yaml` and writes `data/status.json` (served as `/status.json`) and `data/state.json` (internal, hashes).

- Red dot on a card: page not reachable (connection error, 404/410, 5xx; 401/403 count as online), or a short page (under 400 characters of text) that says it is offline/in maintenance despite status 200, e.g. ogv.mkv.at "Service offline".
- "Neu": the visible text (without scripts, tags and digits) changed and stayed changed for two checks. Shown for 7 days, only after a 7-day learning phase, and not for pages that change more than 3 times a week (rotating content, Facebook).
- Not monitoring: no alerts.

## Available Icons

### General
`home`, `cloud`, `image`, `globe`, `www`, `website`, `flag`, `search`, `calculator`, `code`, `help-circle`, `book`, `edit`, `terminal`, `message-square`, `play-circle`, `mail`, `calendar`, `file-text`, `clipboard`, `link`, `star`, `heart`, `settings`, `user`, `users`, `folder`, `download`, `upload`, `external-link`, `rss`, `database`, `server`, `shield`, `lock`, `unlock`, `key`, `bell`, `contact`

### Country Flags
`flag-at` (Austria), `flag-de` (Germany), `flag-ch` (Switzerland), `flag-eu` (EU)

### Austrian Bundeslaender
`flag-wien`, `flag-noe`, `flag-ooe`, `flag-stmk`, `flag-ktn`, `flag-sbg`, `flag-tirol`, `flag-vbg`, `flag-bgld`

### Dynamic Color Flags
Create custom three-stripe horizontal flags using the format `couleur-color1-color2-color3`:

```yaml
icon: "couleur-red-white-gold"    # Red, white, gold stripes
icon: "couleur-black-red-yellow"  # German flag colors
icon: "couleur-#003399-white-#ed2939"  # Blue, white, red (hex colors)
```

Colors can be CSS color names (red, white, gold, blue, etc.) or hex codes (#ff0000, #ffffff).

## Docker Configuration

### Network Setup

The container uses an external Docker network called `dockernet`. You need to create it manually before starting:

```bash
docker network create dockernet
```

Alternatively, modify `docker-compose.yml` to use a local network:

```yaml
networks:
  dockernet:
    external: true
```

Change to:

```yaml
networks:
  dockernet:
    driver: bridge
```

### Volumes

The `config/` directory is mounted as a volume, allowing you to edit `links.yaml` without rebuilding the container:

```yaml
volumes:
  - ./config:/data/config:ro
```

Changes to `links.yaml` take effect on page refresh.

### Restarting the Container

To restart the container after configuration changes:

```bash
docker compose up -d
```

### Editing the Site

The site lives in `public/` and is bind-mounted into the nginx container, so changes to `index.html`, `app.js`, `styles.css` etc. are live immediately (no rebuild). During development nginx sends `Cache-Control: no-store` for everything.

Changes to `nginx.conf` need `docker compose restart portal`.

## License

MIT
