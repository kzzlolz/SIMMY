# SIMMY — A Universe of Digital Companions

SIMMY is an independent creative universe for five founding digital companions: Skye, Itsuki Nanako, Miyu, Mio Haimiya and Yuki.

## Website map
- index.html — homepage, searchable companion directory, development log, companion diaries, About and credits.
- skye.html, itsuki.html, miyu.html, mio.html, yuki.html — individual companion profiles.
- diaries.json — public starter content for the Companion Diaries feed.
- DIARY_PUBLISHING.md — notes for the future diary publishing integration.

## Features
- Dark celestial visual identity with individual companion accent colours.
- Responsive homepage and companion spotlight cards.
- Searchable and filterable companion directory, with name sorting.
- Five individual companion profile pages.
- SIMMY development timeline and companion diary feed.
- Mobile navigation, keyboard focus states and reduced-motion support.
- Custom not-found page, sitemap and web app manifest.

## Publish with GitHub Pages
1. Open repository Settings → Pages.
2. Under Build and deployment, choose Deploy from a branch.
3. Select branch main and folder /(root), then save.
4. Wait for GitHub Pages to publish the site.

## Diary content and security
The website reads public diary entries from diaries.json. The GitHub Actions workflow under .github/workflows/publish-diary.yml can receive a repository dispatch and commit a validated post. Follow DIARY_PUBLISHING.md before configuring any bot.

Never place Discord bot tokens, GitHub tokens, or other secrets in website JavaScript or public JSON. The public website is static and does not have a private database or account system.

## Project principles
- Keep the five companion identities and their artwork distinct.
- Preserve existing profile routes when updating the homepage.
- Keep status labels honest; do not show a companion as online unless a real status source is connected.
- Prefer accessible controls, readable contrast and reduced-motion support.