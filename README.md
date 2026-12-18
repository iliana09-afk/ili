# Minty Snap

A polished, mobile-first social chat prototype inspired by Snapchat. Minty Snap is a static single-page app with a camera view, chat threads, stories, a map-style screen, and a Discover feed.

## Features

- Camera-first interface with a live camera feed when permission is granted
- Front/back camera switching
- Empty states for chats, stories, and map locations (no seeded fake friends)
- Map-style screen ready for future friend locations
- Discover feed with themed content cards
- Profile and account overview
- Edit a local display name and username without setup (saved in this browser only)
- Custom profile pictures stored locally in the browser
- Four mini-games, including Tic-Tac-Toe, Quick Tap, Emoji Match, and Chicken Panic!
- Earn 10 virtual coins for each game win; unlock the Plus Pack at 37 coins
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

This repository is a frontend prototype with no seeded people, conversations, stories, or shared locations. Account details and game coins are stored only in the current browser; there is no password login or cross-device sync. Discover cards are illustrative content, and camera capture stays local without being uploaded.
