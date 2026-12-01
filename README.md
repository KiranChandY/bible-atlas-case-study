<img src="images/logo.png" width="88" alt="Bible Atlas logo">

# Bible Atlas · Case Study

**The Bible on a 3D globe.** Every story sits where it happened. Tap one to read the verses, see the place then and now, check what archaeology actually says, and hear how different traditions read it.

**[Open the live app →](https://bible-atlas-murex.vercel.app)**  ·  Next.js 15 · React 19 · MapLibre GL · Supabase · Claude API · ONNX Runtime Web

<a href="https://bible-atlas-murex.vercel.app"><img src="images/hero.png" alt="Bible Atlas: Bible stories shown as photo bubbles on a 3D globe" width="100%"></a>

---

## At a glance

![Bible Atlas by the numbers: 1,335 places, 98 stories, 65 finds, 14 journeys, 8 languages](images/by-the-numbers.png)

## Why I built it

Most Bible apps are walls of text. Most Bible maps are static PDFs. But the stories are full of geography: journeys, exiles, sieges, shipwrecks. You lose a lot when you can't see where Nineveh is relative to Jerusalem, or how far Paul actually walked.

I wanted one place where you can **read, see and question** a passage together. It also had to stay honest about what's known, what's debated, and what's only tradition.

## What's inside

| | |
|---|---|
| **98 curated stories** | Genesis to Revelation. Each has a summary, full verse text (WEB + KJV), people, date, a "then" image (public-domain art) and a "now" image (site photos), plus Catholic, Orthodox, Protestant, Jewish and scholarly readings |
| **1,335 Bible places** | Every geocoded place in the Bible, with a confidence level, alternative identifications and every verse that mentions it |
| **65 archaeological finds** | Pinned where they were found and labeled *widely accepted* or *debated*, with cautions, the museum that holds them, and linked verses |
| **14 cinematic journeys** | Abraham, the Exodus, Paul's voyages, Thomas to India and more. The camera flies the route in 3D, stop by stop |
| **Disputed locations** | Sinai, the Red Sea crossing, Emmaus and Jesus' tomb show every proposed site, not just one |
| **Ask** | An AI study companion grounded in the open verse, or "Ask the Bible" for everyday questions |
| **Read aloud** | Natural neural voices that run **on the reader's device**, not on a server |
| **8 languages** | English, Hindi, Tamil, Telugu, Malayalam, Spanish, Portuguese and French: menus, Bible, voice and Ask all follow the language |

![Bible Atlas in eight languages: English, Hindi, Tamil, Telugu, Malayalam, Spanish, Portuguese and French](images/languages.png)

## Design decisions

The calls that shaped the product, and why I made them.

**1. Honesty is a visual layer, not a footnote.**
Faith content gets one thing wrong more than anything else: it presents tradition as fact. So every claim in the UI carries its status. Text, scholarship and tradition are visually separate. Finds are marked accepted or debated. Disputed sites show every candidate. Church tradition gets an evidence rating. The data model enforces this, so a writer can't skip it.

**2. The map is the navigation.**
There's no deep menu tree. You find a story by finding a place. Search, eras and journeys all end up moving the camera. The camera makes one steady move per verse, or none at all, so the reader always knows where they are.

**3. Read-aloud runs on the device, and only after you agree.**
A server TTS bill grows with every reader. Instead, the Kokoro and Piper voice models run in the browser through ONNX Runtime Web inside a Web Worker. The model is about 92 MB, so the app asks first, shows download progress, caches it, and prepares the next verses ahead so reading doesn't stall. Phones get the lighter voices first, because the richer ones are too slow there.

**4. The AI is constrained like an editor would constrain a writer.**
Ask is grounded in the verse and passage on screen. It has to cite references, keep text, history and tradition apart, say "unknown" instead of inventing things, and quote only free translations (WEB, KJV, BSB). When it names a place or a find, the app can open it on the map. There's a crisis-care rule, a per-address rate limit, and daily question limits per plan.

**5. Languages that people actually read the Bible in.**
Hindi, Tamil, Telugu and Malayalam are first-class, not afterthoughts: proper Indic fonts, a default Bible for each language, and a matching voice. The language picker comes at first launch, not buried in settings.

**6. It works without the backend.**
If Supabase isn't configured or can't be reached, the app falls back to static JSON shipped in `public/`. A reader on a bad connection still gets the map and the stories.

## Brand

The mark is a globe with an orbit around a star: the whole world, and the story at its center. The palette comes straight from the app's design tokens, with Electric Blue as the one accent on a dark interface. Type is Geist, with Noto fonts for the Indian scripts.

![Bible Atlas brand: logo, colour tokens and Geist type](images/brand.png)

## Engineering highlights

- **Content is validated at build time.** `npm run content` checks every place slug, archaeology id and verse reference, and fails the build on any mistake. Bad data never ships.
- **3D globe with real terrain.** MapLibre GL 5 globe projection, OpenFreeMap vector tiles, Esri satellite imagery and AWS Terrarium elevation data, with Supercluster for dense areas.
- **Licensed media only.** `/api/media` is a server-side, edge-cached lookup to Wikimedia Commons that returns only freely licensed images, each with its credit and license.
- **Illustrated scenes for places you can't map.** A pixel-art scene system with its own style guide. It even enforces that no two people in a scene look alike, and scenes are checked at build time.
- **Real product plumbing.** Supabase auth (email via a Resend hook, plus optional Google and phone), subscriptions through Stripe and Razorpay (UPI for India), installable PWA with a service worker, share cards, reading plans and streaks.

## Architecture

```mermaid
flowchart LR
  subgraph Browser
    UI[Next.js app<br/>React 19] --> Map[MapLibre globe]
    UI --> Worker[Web Worker<br/>Kokoro / Piper TTS<br/>ONNX Runtime Web]
    UI --> SW[Service worker<br/>offline cache]
  end
  UI -->|/api/ask| Claude[Claude API]
  UI -->|/api/media| Wiki[Wikimedia Commons]
  UI -->|read-only, RLS| SB[(Supabase<br/>stories, places, verses)]
  UI -.->|fallback| JSON[Static JSON<br/>in public/]
  Billing[/api/billing/] --> Stripe & Razorpay
```

## About the source code

This repo is a case study. The app's source code is private, but the product is live at **[bible-atlas-murex.vercel.app](https://bible-atlas-murex.vercel.app)**. I'm happy to walk through the code, the content pipeline and the trade-offs in a call.

## What I'd do next

- Usability sessions with first-time readers in two languages, focused on whether the accepted / debated labels are understood.
- Measure time-to-first-narration on mid-range Android phones and tune which voice loads first.
- Offline packs per journey, so a reader on a pilgrimage can use it without signal.

## Sources & licenses

- Bible text: World English Bible (public domain); King James Version 1769 (public domain)
- Places: [OpenBible.info Bible Geocoding Data](https://github.com/openbibleinfo/Bible-Geocoding-Data), CC BY 4.0
- Photos and art: Wikimedia Commons, each credited with its own license
- Map data © OpenStreetMap contributors; imagery © Esri

---

Designed and built by **[Kiran Chand Yellamelli](https://github.com/KiranChandY)**, design engineer. Product, UX, visual design and front-end are mine; I used Claude Code as a pair programmer for much of the implementation.
[Portfolio](https://kiranchandy.framer.website) · [LinkedIn](https://www.linkedin.com/in/kiran-chandy/)
