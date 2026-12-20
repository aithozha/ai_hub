# AI Thozha

A place to learn, explore and build in tech — AI, machine learning, coding, cloud and more.

- 🌐 Site: https://aithozha.github.io/ai_hub/
- 📸 Instagram: https://www.instagram.com/ai.thozha/
- ▶️ YouTube: https://www.youtube.com/@aithozha

## Adding content

Everything on the home page is driven by two lists near the bottom of `index.html`
(look for `SITE CONTENT`). Add new entries at the **top** of each list (newest first);
cards, pagination (max 2 rows per page) and search update automatically.

```js
const BLOGS = [
  { day: 2, title: "…", desc: "…", date: "Dec 2, 2026", read: "15 min read", url: "days/day2.html" },
  { day: 1, title: "…", desc: "…", date: "Dec 1, 2026", read: "15 min read", url: "days/day1.html" },
];
const PROJECTS = [
  { title: "…", desc: "…", tags: ["Python", "YOLO"], url: "projects/name.html" },
];
```

Projects are numbered automatically (oldest = Project 01).

## Repo layout

```
index.html        → home page (Blogs + Projects, search, light/dark theme)
days/             → one HTML page per daily blog post
assets/img/       → logo-light.png / logo-dark.png (swap with the theme)
assets/css, fonts → shared styles / fonts (when needed)
research/         → research notes behind each post
newsletters/      → the emailed HTML for each day (archive)
```

## Not wired up yet

- Newsletter sign-up shows a "coming soon" message until an email provider is connected.
