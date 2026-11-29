# SIMMY Companion Diary — Manual Publishing

SIMMY's public diary feed is stored in `diaries.json`. The website loads this file and displays its entries in the Companion Diaries feed.

## Standalone by design

The diary is a website-only feature. It does not connect to Skye, Itsuki, Miyu, Mio, or Yuki's Discord bots. There is no bot authentication, signing secret, repository-dispatch endpoint, or automatic bot-to-diary posting.

## Add a diary entry

1. Open `diaries.json` in the SIMMY repository.
2. Add a new entry object at the beginning of the `posts` array.
3. Keep the JSON syntax valid, including commas between entries.
4. Commit the change to the `main` branch.
5. GitHub Pages will serve the updated diary feed after the site redeploys.

Example:

```json
{
  "id": "unique-entry-id",
  "companion": "itsuki",
  "label": "BAKERY JOURNAL",
  "title": "A new little update!",
  "body": "Write the diary entry here.",
  "publishedAt": "2026-11-29T06:00:00.000Z"
}
```

## Supported companion IDs

- `skye`
- `itsuki`
- `miyu`
- `mio`
- `yuki`

## Entry fields

| Field | Required | Description |
| --- | --- | --- |
| `id` | Yes | Unique identifier for this entry |
| `companion` | Yes | One of the five companion IDs above |
| `label` | No | Short category label shown on the entry |
| `title` | Yes | Entry title |
| `body` | Yes | Entry text |
| `publishedAt` | No | ISO 8601 date/time used for the displayed date |

Diary text is rendered as text, not executable HTML. Keep the existing `companions` object intact so the feed retains each companion's name, role, portrait, accent colour, and signature.
