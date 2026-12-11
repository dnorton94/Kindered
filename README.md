# Kindered

Kindered is a friendly, single-page matchmaking MVP that connects people through shared interests and recommends relevant TikTok product videos.

Built for a hackathon with plain HTML, CSS, and JavaScript—no build step required.

## Features

- Select one or more interests from a responsive card interface
- Describe interests by voice or text with automatic tag recognition
- Generate memorable `Color + Animal` usernames
- Create or join an optional group using a shared group code
- Keep group matches isolated from the general matching pool
- Match people by their highest number of shared interests
- Look up saved matches using a generated username
- Show interest-based TikTok video recommendations
- Store profiles locally in the browser using `localStorage`

## Run locally

You can open `index.html` directly, or serve the folder with any static web server:

```bash
python -m http.server 4173
```

Then visit [http://localhost:4173](http://localhost:4173).

Voice capture requires a browser with Web Speech API support and microphone permission. Typed explanations remain available as a fallback.

## How matching works

1. A user selects interests manually or describes them using voice.
2. Kindered generates an unused username.
3. If a group code is supplied, the code is appended to the username and candidates are restricted to that group.
4. Without a group code, the user enters the general matching pool.
5. The candidate with the most overlapping interests is selected, with random tie-breaking.

Example usernames:

- `MintRabbit`
- `WhiteOwlToothbrush`

## TikTok recommendations

The MVP uses a manually curated video catalogue rather than the TikTok Shop API. Videos are mapped to interest tags and shown after matching. Each card credits the creator and links to the original TikTok post.

The included technology demo video is attributed to [@customadventurist](https://www.tiktok.com/@customadventurist/video/7391982189598018859).

## Project structure

```text
.
├── index.html
├── README.md
└── assets/
    └── videos/
```

## Data and privacy

This prototype does not include accounts or a hosted backend. User profiles and matches stay in the current browser's `localStorage`. Clearing site data removes them.

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- Web Speech API
- Browser `localStorage`

## Hackathon scope

Kindered is an MVP. A production version would move profile and matching data to an authenticated database, add moderation, validate media rights, and use a managed product catalogue.
