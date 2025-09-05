# YouTube Performance Tracker (n8n + Airtable)
## What it does

Enter a **topic** and choose a format **(short / medium / long)**.
The workflow pulls the **top 50** YouTube videos from the **last 7 days** for that query+format, fetches stats (title, channel, views, likes, comments, thumbnail, URL), scores each video, and logs everything to **Airtable** for easy filtering/sorting/reporting.

## Why it’s useful

- See what’s **trending this week** for your niche

- Compare **Shorts vs. longer** formats on the same topic

- Turn high performers into **content ideas** fast

- Keep a **living database** your team can share

## Demo video

▶️ Demo: https://youtu.be/m0E1pjtiTO0

## Notes

- Uses **YouTube Data API v3** (search → videos), last 7 days, sorted by viewCount (max 50).

- **Performance Score** = _((likes + 6×comments) / views) × 1000_
  - Comments are up-weighted ×6 (they usually signal stronger engagement than likes).
  - ⚠️ It’s not a perfect metric, but a fast, useful proxy to rank and compare videos at a glance.

- Writes to **Airtable fields**: _Title, Channel, Type, Views, Likes, Comments, Performance, Thumbnail, URL, Search Term_.

- Requires a **YouTube API key** and an **Airtable Personal Access Token** (wired in the workflow).

<img width="1144" height="586" alt="image_2025-09-05_19-31-09" src="https://github.com/user-attachments/assets/82dc6383-8098-4b7e-8524-6cd2ad911714" />
