# 💌 Anniversary Dinner Invitation — Jayps & Mommy

A single-file interactive anniversary dinner invitation website built with HTML, CSS, and JavaScript.

---

## 🚀 How to Open

Just double-click `index.html` — works in any modern browser. No server needed.

To share it, upload `index.html` to any free host:
- [Netlify Drop](https://app.netlify.com/drop) — drag and drop, instant URL
- [GitHub Pages](https://pages.github.com/)
- [Vercel](https://vercel.com/)

---

## ✏️ How to Edit

All editable text is inside the `INVITATION_CONFIG` object near the top of the `<script>` tag in `index.html`. Look for the comment:

```
✏️ EASY EDIT CONFIGURATION (Edit your details here!)
```

### Key fields:

| Field | What it does |
|-------|-------------|
| `wifeName` | Her name shown throughout the site |
| `husbandName` | Your name |
| `anniversaryYears` | Number of years together |
| `eventDateISO` | Date & time of the dinner (ISO format) |
| `venueName` | Restaurant name |
| `googleMapsUrl` | Paste your Google Maps share link here |
| `backgroundMusicUrl` | Paste base64 audio here (see below) |
| `backgroundMusicVolume` | Volume from 0.0 to 1.0 |
| `phoneNumber` | Your number for the RSVP SMS button |
| `smsMessage` | Pre-filled SMS message she'll send |
| `noButtonMessages` | Funny messages when she tries to click NO |
| `loveCards` | The flip cards — edit `emoji`, `front`, and `back` |

---

## 🎵 How to Change the Background Music

1. Go to [https://base64.guru/converter/encode/audio](https://base64.guru/converter/encode/audio)
2. Upload your MP3 file
3. Copy the full output (starts with `data:audio/mpeg;base64,...`)
4. Paste it as the value of `backgroundMusicUrl` in the config

> ⚠️ This will make the HTML file larger depending on the song size.

---

## 🗺️ How to Update the Google Maps Link

1. Open Google Maps on your phone or browser
2. Search for the restaurant
3. Tap **Share** → **Copy link**
4. Paste it as the value of `googleMapsUrl` in the config

---

## 🃏 Flip Cards (Why I Love You)

Each card has three fields:

```js
{
  emoji: '💖',          // shown on the front
  front: 'Funny reason', // what she sees first
  back: 'Sweet reason',  // revealed when she taps/clicks
}
```

Add or remove cards by adding/removing objects in the `loveCards` array.

---

## ✨ Features

- Opening splash screen with envelope animation
- Funny-sweet QA test report card with PASSED stamp
- YES / NO date question (NO button runs away 😂)
- Confetti + Jeonghan approval popup on YES 😂
- Dinner details with Google Maps + Add to Calendar
- Live countdown timer to the anniversary date
- "Why I Love You" flip cards (tap to reveal)
- RSVP SMS button ("Text Daddy: I'm coming!")
- Romantic piano background music
- Mute/unmute button
- Lavender color theme (Mommy's favorite color 💜)
- Fully mobile-responsive

---

## 📁 Files

| File | Description |
|------|-------------|
| `index.html` | The entire website (single file) |
| `base64.txt` | Original base64 of the background music |
| `jh2.txt` | Base64 of Jeonghan's photo |
| `README.md` | This file |

---

Made with ❤️ by Jayps for Mommy • 8 Years 💍
