<div align="center">

<img src="images/logo.png" width="110" alt="Filmhows logo" />

# Filmhows

**Every film. Every series. Every country.**

A free film & series tracker for world-cinema lovers — log what you watch, react to it, and fill up your cinema passport, country by country.

[**🎬 Open the app → filmhows.com/app**](https://filmhows.com/app) &nbsp;·&nbsp; [Website](https://filmhows.com) &nbsp;·&nbsp; [Instagram](https://instagram.com/filmhows)

![Status](https://img.shields.io/badge/status-open%20beta-66103C) ![Platform](https://img.shields.io/badge/platform-web%20%2F%20PWA-66103C) ![Price](https://img.shields.io/badge/price-free-66103C)

</div>

---

## About

Filmhows started as a world-cinema community on Instagram (120K+ followers) sharing films from Korea to Iran to Brazil. The **Filmhows app** is the next step: a place where that community can track everything they watch and see their taste mapped across the world.

No download needed — it runs in any browser and can be added to the home screen like a native app.

<div align="center">
<img src="images/discover.jpg" width="32%" alt="Discover" />
<img src="images/tracking.jpg" width="32%" alt="Tracking" />
<img src="images/reactions.jpg" width="32%" alt="Reactions" />
</div>

## Features

- 🔎 **Discover** – trending titles, films and series by country, and *where to watch* (India region)
- ✅ **Track** – mark films as watched, tick off episodes (with episode stills), keep a Watching / Watched / Watchlist library
- ⭐ **React** – star ratings, "how did you feel?" moods, favourite character, and craft ratings (story, direction, acting, music…), shown as community percentages
- 💬 **Discuss** – comments on every film and episode, with spoiler tags and community reporting
- 🌍 **Cinema passport** – a world map (drawn with India's official boundaries) that lights up with every country you watch, plus hours watched, languages and countries explored
- 👤 **Profiles** – Google sign-in, @usernames, profile photos, light & dark theme
- 📝 **Built-in feedback** – users can send feedback from inside the app during the beta

<div align="center">
<img src="images/passport.jpg" width="32%" alt="Cinema passport" />
<img src="images/feedback.jpg" width="32%" alt="Feedback" />
<img src="images/cover.jpg" width="32%" alt="Filmhows" />
</div>

## How it works

```mermaid
flowchart LR
    U["📱 User's browser<br/>(PWA, local-first)"] -->|static app| P["Cloudflare Pages<br/>global CDN"]
    U -->|film data & posters| W["Cloudflare Worker<br/>API relay + edge cache"]
    W --> T["TMDB API"]
    U -->|login, sync, reactions,<br/>comments, feedback| S["Supabase<br/>Postgres + Auth + Storage"]
```

- **No servers to manage.** The app is a static site served from Cloudflare's CDN, so traffic spikes cost nothing.
- **Local-first.** Everything is saved on the device first; only changes sync to the database (cursor-based sync with soft deletes). Film data is cached in the browser, so most taps never hit the backend.
- **API relay.** A small Cloudflare Worker keeps the TMDB key secret, caches responses at the edge, and serves posters to users on networks that block TMDB directly.
- **Secure by design.** Row Level Security on every table (users can only touch their own rows), aggregate stats via security-definer functions (no individual votes exposed), rate-limit triggers against spam, and a strict Content-Security-Policy.
- **Works where users are.** Detects Instagram/Facebook in-app browsers (where Google sign-in is blocked) and guides users out to Chrome/Safari, returning them to the same screen.

## Tech stack

| Layer | Tech |
|---|---|
| Frontend | Vanilla JavaScript PWA, hash router, CSS variables (light/dark), service worker |
| Hosting | Cloudflare Pages |
| Edge | Cloudflare Workers (API relay, caching) |
| Backend | Supabase — PostgreSQL, Row Level Security, RPC functions, Google OAuth (PKCE), Storage |
| Data | TMDB API |
| Testing | Playwright (UI flows, CSP checks, multi-device sync), PGlite (SQL tests) |

## What I learned

Designing a product end to end — from idea and branding to database security, caching, cost planning (staying on free tiers until real scale) and launching to an audience — then iterating fast on real user feedback.

The app was designed and built with **Claude (Anthropic) as an AI coding partner**; product decisions, design direction, testing and launch were mine.

## Credits

Film and TV data and images are provided by [TMDB](https://www.themoviedb.org/).
This product uses the TMDB API but is not endorsed or certified by TMDB.

---

<div align="center">

Made with 🍿 by **Pranjal Dubey** · [filmhows.com](https://filmhows.com)

</div>
