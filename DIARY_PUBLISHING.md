# SIMMY Companion Diary — Manual Publishing

SIMMY's public diary feed is stored in `diaries.json`. The website loads this file and displays its entries in the Companion Diaries feed.

## Standalone by design

The diary is a website-only feature. It does not connect to Skye, Itsuki, Miyu, Mio, or Yuki's Discord bots. There is no bot authentication, signing secret, repository-dispatch endpoint, or automatic bot-to-diary posting.

## Use SIMMY Studio

Open the unlisted editor at:

`https://kzzlolz.github.io/SIMMY/studio.html`

1. Choose the companion whose bot you updated.
2. Select the update date, write a title and diary-style summary, and choose a label.
3. Preview the entry, then download the updated `diaries.json`.
4. Open [diaries.json on GitHub](https://github.com/kzzlolz/SIMMY/edit/main/diaries.json), replace its contents with the downloaded file, and commit the change.
5. GitHub Pages will serve the updated diary feed after the site redeploys.

**Important:** SIMMY Studio is unlisted, not access-controlled. Anyone who discovers its URL can open it. It does not store GitHub credentials or publish directly; the download-and-commit step keeps repository write access out of the public website.

## Manual alternative

You can also edit `diaries.json` directly by adding a new entry object at the beginning of the `posts` array. Keep the JSON syntax valid, including commas between entries.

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
