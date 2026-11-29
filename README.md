# SIMMY — A Universe of Digital Companions

SIMMY is an independent creative universe for five founding digital companions: Skye, Itsuki Nanako, Miyu, Mio Haimiya and Yuki.

## Website map
- index.html — homepage, searchable companion directory, development log, companion diaries, About and credits.
- skye.html, itsuki.html, miyu.html, mio.html, yuki.html — individual companion profile pages.
- diaries.json — public diary entries and companion display information.

## Features
- Dark celestial visual identity with individual companion accent colours.
- Responsive homepage and companion spotlight cards.
- Searchable and filterable companion directory, with name sorting.
- Five individual companion profile pages.
- SIMMY development timeline and companion diary feed.
- Manual diary publishing by editing diaries.json.
- Mobile navigation, keyboard focus states and reduced-motion support.
- Custom not-found page, sitemap and web app manifest.

## Publish with GitHub Pages
1. Open repository Settings → Pages.
2. Under Build and deployment, choose Deploy from a branch.
3. Select branch main and folder /(root), then save.
4. Wait for GitHub Pages to publish the site.

## Companion Diaries
The website reads diary entries directly from `diaries.json`. Entries are maintained manually in that file; there is no Discord bot connection, bot authentication, repository-dispatch endpoint, or automated bot publishing workflow.

To publish an entry, add an object to the beginning of the `posts` array in `diaries.json`:

```json
{
  "id": "unique-entry-id",
  "companion": "skye",
  "label": "A SMALL NOTE",
  "title": "A little update",
  "body": "Write the diary entry here.",
  "publishedAt": "2026-11-29T06:00:00.000Z"
}
```

Use one of these companion IDs: `skye`, `itsuki`, `miyu`, `mio`, or `yuki`. Keep each entry's ID unique. The `publishedAt` field is optional; when supplied, use an ISO 8601 date/time. Commit the updated JSON file to publish the entry.

Never put bot tokens, GitHub tokens, or other credentials in the website or diary data.

## Project principles
- Keep the five companion identities and their artwork distinct.
- Preserve existing profile routes when updating the homepage.
- Keep status labels honest; do not show a companion as online unless a real status source is connected.
- Prefer accessible controls, readable contrast and reduced-motion support.
