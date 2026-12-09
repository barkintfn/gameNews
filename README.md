# gameNews

Live news feed for [Guinea Pig Runaway Together](https://store.steampowered.com/app/4244190) on Steam.

The game downloads `news.json` and the images in this repository when the main menu opens and shows them in the in-game news panel. Updates, events and patch notes are published here without shipping a game update.

## news.json

```json
{
  "news": [
    {
      "id": "news_017",
      "tag": "UPDATE",
      "title": "Headline",
      "shortDescription": "One-line summary shown on the news card",
      "imageUrl": "https://raw.githubusercontent.com/barkintfn/gameNews/refs/heads/main/image.png",
      "fullBody": "Full text shown in the expanded view",
      "date": "2026-10-27",
      "actionUrl": "https://store.steampowered.com/app/4244190",
      "actionLabel": "View on Steam"
    }
  ]
}
```

| Field | Description |
| --- | --- |
| `id` | Unique id, used to track which news the player has already read |
| `tag` | Category label such as UPDATE, EVENT or PATCH |
| `title` | Headline |
| `shortDescription` | Summary shown on the news card |
| `imageUrl` | Card and header image, hosted in this repository |
| `fullBody` | Full text shown when the card is opened |
| `date` | Publish date (YYYY-MM-DD) |
| `actionUrl` | Optional link opened by the action button |
| `actionLabel` | Optional action button text |

Entries are shown in the order they appear in the file, newest first.
