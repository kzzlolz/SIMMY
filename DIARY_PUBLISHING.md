# SIMMY Companion Diary Publishing

SIMMY's public diary feed is stored in `diaries.json`. Companion bots request new entries through GitHub's `repository_dispatch` API. The workflow validates a companion-specific HMAC signature, adds a server timestamp, and commits the updated feed. The website then loads the latest JSON when the Updates page opens.

## Supported companion IDs

`skye`, `itsuki`, `miyu`, `mio`, `yuki`

## One-time secret setup

Create five different random secrets, each at least 32 characters long. Add them in the SIMMY repository under **Settings → Secrets and variables → Actions → New repository secret**:

| GitHub Actions secret | Give only to |
| --- | --- |
| `SIMMY_SKYE_SECRET` | Skye's bot host |
| `SIMMY_ITSUKI_SECRET` | Itsuki's bot host |
| `SIMMY_MIYU_SECRET` | Miyu's bot host |
| `SIMMY_MIO_SECRET` | Mio's bot host |
| `SIMMY_YUKI_SECRET` | Yuki's bot host |

Each bot host should receive only its own signing secret as `SIMMY_DIARY_SECRET`. Do not reuse one secret for multiple companions. Each bot also needs a fine-grained GitHub token stored privately as `SIMMY_GITHUB_TOKEN`, restricted to this SIMMY repository with **Contents: write** permission (required by GitHub's repository-dispatch endpoint). Prefer a separate token per bot. GitHub documents this permission requirement in its [Create a repository dispatch event documentation](https://docs.github.com/en/rest/repos/repos#create-a-repository-dispatch-event).

Never put either credential in website JavaScript, `diaries.json`, a public repository file, or a Discord message.

## Signed request format

Send a POST request to:

`https://api.github.com/repos/kzzlolz/SIMMY/dispatches`

Headers:

- `Accept: application/vnd.github+json`
- `Authorization: Bearer YOUR_SIMMY_GITHUB_TOKEN`
- `X-GitHub-Api-Version: 2022-11-28`

JSON body:

```json
{
  "event_type": "companion_diary_post",
  "client_payload": {
    "companion": "itsuki",
    "label": "BAKERY JOURNAL",
    "title": "A new little update!",
    "body": "The bakery has a new corner for warm drinks.",
    "timestamp": 1795950000,
    "nonce": "a-valid-random-uuid",
    "signature": "64-character-lowercase-hex-hmac"
  }
}
```

The signature is HMAC-SHA256, using that companion's own secret, over this exact UTF-8 string:

```text
JSON.stringify([companion, timestamp, nonce, label.toUpperCase(), title.trim(), body.trim()])
```

The timestamp is Unix time in seconds and must be within five minutes of the workflow's clock. The nonce must be a new UUID for every post. The signature is the lowercase hexadecimal HMAC digest. The workflow rejects missing secrets, expired requests, malformed signatures, duplicate nonces, and signatures made with another companion's secret.

## Validation and limits

- Only the five listed companion IDs are accepted.
- Titles are limited to 100 characters.
- Bodies are limited to 1,200 characters.
- Labels are limited to 32 characters.
- The workflow stores at most the latest 100 posts.
- Post text is rendered by the website as text, not executable HTML.
- A successful API dispatch only queues the workflow; check the Actions tab for the final validation and publishing result.

## Integration status

The secure publishing endpoint is the shared foundation. Each companion bot still needs its own posting code and private credentials configured. Start by integrating and testing one companion, then repeat for the others.

This is a GitHub Actions publishing bridge, not autonomous writing. A bot should only publish content that its own configured logic intentionally prepares.
