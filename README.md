# SIMMY

SIMMY is a straightforward website introducing five companion bots: Skye, Itsuki Nanako, Miyu, Mio Haimiya and Yuki.

## Website pages

- `index.html` — Home, searchable Profiles, Updates, About and Credits.
- `skye.html`, `itsuki.html`, `miyu.html`, `mio.html`, `yuki.html` — individual companion profiles.
- `site.css` — shared responsive styling.
- `site.webmanifest` — installable-site metadata.
- `404.html` — custom not-found page.

## Companion roles

- **Skye** — Server Assistant.
- **Itsuki Nanako** — Community Companion.
- **Miyu** — Server Assistant.
- **Mio Haimiya** — Moderation Companion.
- **Yuki** — Community Mascot.

## Current status

The website is static and does not currently connect to a public bot-status endpoint. It deliberately does not claim that a bot is online or offline. A real public status source must be connected before live availability can be displayed.

## Publishing

The site uses HTML, CSS and JavaScript and can be published with GitHub Pages:

1. Open repository Settings → Pages.
2. Under Build and deployment, choose Deploy from a branch.
3. Select branch `main` and folder `/(root)`, then save.

## Maintenance notes

- Keep names, roles, descriptions and capabilities accurate.
- Update the Updates section when meaningful project changes are published.
- Keep the website independent from Discord bot authentication and credentials.
- Never put bot tokens, private keys or other secrets in public website files.
