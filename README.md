# Barber - Interactive TikTok Live Game

> A million hairs to shave, and chat keeps growing them back.

![Barber](thumbnail.webp)

Shave a whole head of a million hairs live. Drag the clippers yourself or let Auto shave, while viewers' gifts grow patches back with their names.

**[Play Barber on Livecade](https://livecade.io/games/barber/?utm_source=github&utm_medium=readme&utm_campaign=barber)** - runs as a single browser source in OBS, Streamlabs, or TikTok LIVE Studio. Nothing for viewers to install.

## How viewers play

Viewers take part with the actions TikTok already gives them: **gifts**, **likes**, **follows**. Every action below is rebindable, so you decide which interaction drives which effect.

| Action | What it does |
| --- | --- |
| **Snip** | Scissors snip hair off: 5,000 for 20 likes and 10,000 for a TikTok gift by default |
| **Sprout** | 5,000 hairs grow back. A follow by default |
| **Tuft** | 10,000 hairs grow back. A Rose by default |
| **Patch** | 40,000 hairs grow back. A Finger Heart by default |
| **Razor** | A straight razor shaves one long stripe, 50,000 hairs. A Rosa by default |
| **Hair Tonic** | A bottle pours tonic and 100,000 hairs grow back. A Doughnut by default |
| **Helper** | A second clipper with the sender's name shaves until it has taken 100,000 hairs off, counting as it goes. A Capybara by default |
| **Mohawk** | A stripe of 200,000 hairs grows back, front to back. A Hat and Mustache by default |
| **Wax Strip** | A wax strip is pressed on and ripped off with 150,000 hairs. A Hand Heart by default |
| **Clean Shave** | The whole head in one sweep and an instant win, with the sender's face on the shaver. A Money Gun by default |
| **Full Regrow** | A giant bottle with the sender's face pours over the head: every hair grows back and the barber loses a win. A Galaxy by default |

## How it works

### Drag to shave

Drag the clippers over the head in the dashboard preview, or set it to Auto and watch it shave.

### Gifts grow it back

Each gift adds an exact number of hairs, shown with the sender's name. You set the number on every trigger.

### Or help the barber

Snips, a razor, a wax strip and a helper clipper cut hair away.

### Stay bald to win

At 0 hairs a countdown runs. Keep it clean to the end for +1 WIN and a new customer.

## About the game

Barber puts a customer in the chair on your stream with a full head of hair: 1,000,000 hairs on the counter. Drag the clippers across the head in your dashboard preview and they cut a clean strip down to stubble, the hair flying off and piling on the cape. Turn the head to get at the sides and the back. Prefer to read chat? Set it to Auto and it shaves the whole head by itself.

### Chat grows it back

Viewers fight the barber. Every gift is worth an exact number of hairs, and the stream shows it: the sender's name with +10,000 where the hair grows, and the counter climbing in red. Out of the box a follow grows 5,000 back, a Rose 10,000, a Finger Heart 40,000, a Doughnut pours hair tonic for 100,000, a Hat and Mustache grows a mohawk of 200,000, and a Galaxy pours a giant bottle over the head: every hair grows back and the barber loses a win. On a head that is already full the hair grows thicker and the count goes past a million.

### Or helps the barber

The other side helps: every 20 likes snip 5,000 hairs off and a TikTok gift 10,000, a Rosa sends a straight razor down one long stripe for 50,000, a Capybara sends a helper clipper with the sender's name that works until it has taken 100,000 off, a Hand Heart presses a wax strip on and rips off 150,000, and a Money Gun shaves the whole head in one sweep for an instant win.

### Keep it clean to win

At 0 hairs a countdown starts. Keep the head bald until it runs out and it is +1 WIN, then the next customer sits down with a fresh head of hair. Any regrowth during the countdown cancels it.

## What it looks like on stream

<img src="stream.webp" alt="Barber running on a TikTok Live" width="320">

[Watch Barber gameplay](https://cdn.livecade.io/games/barber.mp4)

## What you can configure

- **Language** - Thirteen languages for everything on screen
- **Who shaves** - You drag the clippers, or Auto shaves the whole head by itself. You by default
- **Keep it clean for** - How long the head must stay bald for a win, 3 to 60 seconds. 10 by default
- **Auto speed** - Relaxed, normal or fast
- **Other gifts grow hair** - A gift with no trigger of its own still grows hair back by its coins. On by default
- **Graphics** - Fast draws fewer layers of hair, for PCs where the game or the stream stutters
- **Colors and background** - The counter plate and accent colours, and a barbershop, a colour or your own picture behind the head

## Languages

English, Spanish, Portuguese, French, German, Italian, Indonesian, Arabic, Turkish, Russian, Hindi, Romanian, Filipino

## FAQ

<details>
<summary><strong>How do I play Barber?</strong></summary>

Open the game in your dashboard and drag over the head in the preview to shave; drag beside it to turn it. Or set Who shaves to Auto and it runs by itself.

</details>

<details>
<summary><strong>What do viewers do?</strong></summary>

Their gifts either grow hair back (a Rose, a Finger Heart, a Doughnut, a Hat and Mustache, a Galaxy) or help you shave (likes, a TikTok gift, a Rosa, a Capybara, a Hand Heart, a Money Gun). Every trigger can be rebound in the dashboard.

</details>

<details>
<summary><strong>How do I win a customer?</strong></summary>

Shave all 1,000,000 hairs, then keep the head bald while the countdown runs. Any hair growing back cancels it.

</details>

<details>
<summary><strong>Will Barber run on my PC?</strong></summary>

It draws the head and its hair in 3D on the computer running your stream. Try it in the dashboard preview first, and if it stutters, set Graphics to Fast.

</details>

<details>
<summary><strong>How do I add Barber to my TikTok Live?</strong></summary>

Add one browser source URL to OBS or TikTok LIVE Studio and go live. The game is a 9:16 vertical overlay, and there is no plugin or app to install.

</details>

## Setup

1. [Create a Livecade account](https://app.livecade.io/register?utm_source=github&utm_medium=cta&utm_campaign=barber)
2. Copy your overlay browser source URL
3. Paste it into OBS, Streamlabs, or TikTok LIVE Studio
4. Pick Barber, set your triggers, and go live

Runs in the browser, so it works on Windows and macOS with nothing to download. [See all TikTok Live games](https://livecade.io/tiktok-live-games/?utm_source=github&utm_medium=readme&utm_campaign=barber).

---

_This repository documents Barber, a hosted interactive game by [Livecade](https://livecade.io/?utm_source=github&utm_medium=footer&utm_campaign=barber). The game runs on Livecade's platform, so there is no source to install here._
