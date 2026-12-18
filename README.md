# Minty Snap

A polished, mobile-first social chat prototype inspired by Snapchat. Minty Snap is a static single-page app with a camera view, chat threads, stories, a map-style screen, and a Discover feed.

## Features

- Camera-first interface with a live camera feed when permission is granted
- Front/back camera switching
- 24-hour style stories viewer
- Direct chat threads with message composer
- Friend presence indicators and unread states
- Map-style friend locations
- Discover feed with themed content cards
- Profile and account overview
- Custom profile pictures stored locally in the browser
- Mini Games, including an easier-paced Tic-Tac-Toe bot, a five-round reaction challenge, and Emoji Match
- Responsive layout for phones and desktop browsers
- No build step or package installation required

## Run locally

From the repository directory:

```bash
python3 -m http.server 4173
```

Open `http://localhost:4173` in a modern browser.

Camera access requires HTTPS or `localhost`. When permission is unavailable or denied, the app automatically shows a designed fallback camera scene.

## Project structure

- `index.html` - complete UI, styles, demo data, and interactions

## Demo behavior

This repository is a frontend prototype. Contacts, stories, map locations, friend presence, messages, and Discover content are local demo data and reset with the page. Camera capture also remains local and is not uploaded.
