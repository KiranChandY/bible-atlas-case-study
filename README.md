<img src="images/logo.png" width="88" alt="Bible Atlas logo">

# Bible Atlas · Case Study

**The Bible on a 3D globe.** Every story sits where it happened. Tap one to read the verses, see the place then and now, check what archaeology actually says, and hear how different traditions read it. Then bring your people: walk into a room as your character, pray for each other and study a passage together.

**[Open the live app →](https://bible-atlas-murex.vercel.app)**  ·  Next.js 15 · React 19 · MapLibre GL · Supabase · Claude API · ONNX Runtime Web · WebRTC

<a href="videos/hero.mp4"><img src="images/hero.gif" alt="From the globe to Noah’s ark, the Red Sea, Jonah’s fish and a chapel where people gather to pray" width="100%"></a>

<sub>Tap any animation on this page to open the full video.</sub>

---

## At a glance

![Bible Atlas by the numbers: 1,335 places, 98 stories, 65 finds, 14 journeys, 8 languages, 3 rooms, 12 characters](images/by-the-numbers.png)

## Why I built it

Most Bible apps are walls of text. Most Bible maps are static PDFs. But the stories are full of geography: journeys, exiles, sieges, shipwrecks. You lose a lot when you can't see where Nineveh is relative to Jerusalem, or how far Paul actually walked.

I wanted one place where you can **read, see and question** a passage together. It also had to stay honest about what's known, what's debated, and what's only tradition.

The first version did that, but you used it alone. Prayer and Bible study are things people usually do together, so the next version is built around that: **rooms** you can walk around in, with the people you invite.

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
| **8 languages** | English, Hindi, Tamil, Telugu, Malayalam, Spanish, Portuguese and French: menus, Bible, read-aloud and Ask all follow the language |
| **Rooms** | Invite-only places to pray, study the Bible or share quiet time: a stone chapel, a prayer garden and a house church |
| **Characters** | Twelve original pixel characters. Pick one, then walk, sit, read, pray, worship, clap and wave |
| **Your people** | Add family and friends by invite link, and send a gentle reminder to read or pray |

![Bible Atlas in eight languages: English, Hindi, Tamil, Telugu, Malayalam, Spanish, Portuguese and French](images/languages.png)

## Reading where it happened

<a href="videos/scenes.mp4"><img src="images/scenes.gif" alt="Creation, Noah’s ark, the flood, the Red Sea and Jonah’s fish, drawn by the app verse by verse" width="100%"></a>

Every book of the Bible has scenes. Where a place is known, the story plays on the map. Where it isn't, the app draws an illustrated world instead of dropping a guessed pin. God is never drawn, and everything on screen comes from the verse.

<a href="videos/journey.mp4"><img src="images/journey.gif" alt="Abraham’s journey from Ur to Mount Moriah, stop by stop" width="100%"></a>

Journeys move stop by stop, and each stop says when its location is debated or approximate.

## Praying and studying together

A room is a place, not a chat window. You create one, choose what it's for (prayer, Bible study or quiet time) and share an eight-character code. Everyone who joins appears as their character and can walk around, sit down and take part.

### Pray together

<a href="videos/prayer.mp4"><img src="images/prayer.gif" alt="The stone chapel: Maya shares a request, and the room prays for her mom" width="100%"></a>

- **A prayer wall you walk up to.** It opens the room's prayer list. Share a request with your name or without it.
- **"I prayed."** One tap tells someone they were prayed for, and the count shows how many people did.
- **Requests don't stay forever.** Only people in the room see them, and they disappear after 30 days.

### Study the Bible together

<a href="videos/study.mp4"><img src="images/study.gif" alt="The house church: a small group reads Acts 16 together while the host leads" width="100%"></a>

- **One person leads, everyone follows.** The host moves through the passage verse by verse, and it changes on every screen.
- **The map is still there.** Tap *Follow on the map* and the globe moves with the host's passage, so the group sees where it happened.
- **Walk up to the open Bible** on the lectern or the table to open the passage.

### Talk

<a href="videos/garden.mp4"><img src="images/garden.gif" alt="The prayer garden: Maya walks up to Grace and they talk" width="100%"></a>

- **Room voice** for up to eight people, audio only. Join with your mic or just listen, and raise a hand to speak.
- **Nearby talk.** Walk up to someone and ask to talk. If they say yes, only the people in that talk hear it. Walk away and it ends.
- **Text chat** shows as a speech bubble over your character as well as in the chat.

### Characters

<a href="videos/characters.mp4"><img src="images/characters.gif" alt="The twelve characters walk in, then wave, pray, worship, read and clap" width="100%"></a>

Your character is how people recognize you in rooms, in chat and in reminders. The gestures are the ones people use in prayer and worship, so you can take part without typing or speaking.

### Between rooms

*Your people* is a short list of family and friends who agreed to be there. You can remind each person once a day, to read or to pray, using set wording only. If you turn it on, they see a check mark on days you read, and never what you read. A scheduled room sends a notification about 10 minutes before it starts.

<sub>The films are drawn with the app's own scenes, rooms and characters, using example people and messages. The globe and journey films are illustrations made from the app's map data.</sub>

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

**7. A room is a place, so being there counts.**
In a chat, someone who says nothing is invisible. In a room, you can see a friend sitting in the pew or standing with their hands raised. Presence carries the meaning, which suits prayer better than a message feed does. The objects in the room are the interface: the lectern opens the passage and the prayer wall opens the requests.

**8. Twelve finished characters instead of an editor.**
An earlier build had a character maker with separate hair, clothes and colors. It's now a simple choice of twelve. That means fewer combinations, but every character looks exactly as drawn, from every side and in every pose, and choosing one takes seconds. The parts engine is still in the code for when customizing comes back.

**9. Safety is part of the room, not a settings page.**
Rooms are invite-only, there's no people search and there are no private text messages. Email addresses, links, phone numbers and requests for money are blocked in what people write. Hosts can mute, remove, lock and end. Anyone can block or report. These limits cut some convenience on purpose, because prayer requests are personal and faith groups are a target for scams.

**10. Reminders that can't turn into pressure.**
One reminder per person per day, only "read" or "pray", and no free text. Muting someone is silent. Sharing that you read today is off until you turn it on.

## Structure

![Information architecture: Home, Explore, Bible, AI and Profile, with rooms opening from Home, an invite or a notification](images/ia.png)

![The flow for starting a room, joining it, praying and studying together](images/flow.png)

## Iterations

Each version below was rendered from the project's own history.

![Characters, from simple blocks on December 13 to the twelve drawn characters on December 18](images/evo-characters.png)

![The chapel, garden and house church: first version, redesign and now](images/evo-rooms.png)

![Home, first launch, Ask the Bible and Finds](images/screens.png)

## How rooms took shape

| Step | What changed | What it does for people |
|---|---|---|
| 1 | Text rooms with a chat, a prayer list and a shared passage | Covers the core: who can enter, what they share and what the host controls |
| 2 | Rooms became places you walk around in | You see who is with you and what they're doing, instead of a list of names |
| 3 | Voice, then nearby talk with a yes or no | Groups can pray aloud, and nobody is pulled into a call |
| 4 | Full-screen room with a dock, and panels that slide over it | The place stays in view, even on a phone |
| 5 | Home now opens with *Create a room* and *Invite* | Praying together is the first thing you see |

## Brand

The mark is a globe with an orbit around a star: the whole world, and the story at its center. The palette comes straight from the app's design tokens, with Electric Blue as the one accent on a dark interface. Type is Geist, with Noto fonts for the Indian scripts.

![Bible Atlas brand: logo, colour tokens and Geist type](images/brand.png)

## Engineering highlights

- **Content is validated at build time.** `npm run content` checks every place slug, archaeology id and verse reference, and fails the build on any mistake. Bad data never ships.
- **3D globe with real terrain.** MapLibre GL 5 globe projection, OpenFreeMap vector tiles, Esri satellite imagery and AWS Terrarium elevation data, with Supercluster for dense areas.
- **Licensed media only.** `/api/media` is a server-side, edge-cached lookup to Wikimedia Commons that returns only freely licensed images, each with its credit and license.
- **Illustrated scenes for places you can't map.** A pixel-art scene system with its own style guide. It even enforces that no two people in a scene look alike, and scenes are checked at build time.
- **Rooms are drawn in code.** Each place is a tile map painted on a canvas, with solid furniture, seats, lamplight and shafts of sun. People and objects are sorted by depth, and tapping a spot finds a path around the furniture.
- **Characters are data, not image files.** Four sides and six poses are stored as small pixel grids with their own palettes. A saved character is a few numbers on the profile.
- **Movement stays light.** Position updates go over a Supabase live channel at most about 11 times a second, only when something changes, and each screen smooths the steps in between.
- **Voice goes person to person.** WebRTC connects people directly, so audio isn't recorded and there's no media server to pay for. An optional relay helps on networks that block direct calls.
- **The database enforces the rules.** Row-level security closes every room table, and joining, hosting and prayer requests go through functions that check who is asking. The contact, link and money screen, the rate limits and the host's mute for chat and prayer requests all run in Postgres, so a modified client can't skip them.
- **Notifications follow your clock.** A scheduled database job checks every five minutes for daily reminders and rooms about to start, then sends web push.
- **Real product plumbing.** Supabase auth (email via a Resend hook, plus optional Google and phone), subscriptions through Stripe and Razorpay (UPI for India), installable PWA with a service worker, share cards, reading plans and streaks.

## Architecture

```mermaid
flowchart LR
  subgraph Browser
    UI[Next.js app<br/>React 19] --> Map[MapLibre globe]
    UI --> Worker[Web Worker<br/>Kokoro / Piper TTS<br/>ONNX Runtime Web]
    UI --> SW[Service worker<br/>offline cache, push]
    UI --> Room[Room engine<br/>canvas places + characters]
  end
  Room <-->|who is here, positions| RT[Supabase Realtime]
  Room <-->|voice, WebRTC| Peers[Other people<br/>in the room]
  Room -->|chat, prayers, passage| Rules[(Supabase<br/>rooms, people, rules)]
  Rules -->|reminders, room starting| Push[/api/push/]
  Push -->|web push| SW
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
- Test rooms with real small groups, and watch whether people pray in them or mostly chat.
- Translate the room screens. The map, Bible and Ask speak eight languages, but rooms are in English for now.
- Make rooms work better with a screen reader, since the place itself is drawn on a canvas.
- Offline packs per journey, so a reader on a pilgrimage can use it without signal.

## Sources & licenses

- Bible text: World English Bible (public domain); King James Version 1769 (public domain)
- Places: [OpenBible.info Bible Geocoding Data](https://github.com/openbibleinfo/Bible-Geocoding-Data), CC BY 4.0
- Photos and art: Wikimedia Commons, each credited with its own license
- Map data © OpenStreetMap contributors; imagery © Esri

---

Designed and built by **[Kiran Chand Yellamelli](https://github.com/KiranChandY)**, design engineer. Product, UX, visual design and front-end are mine; I used Claude Code as a pair programmer for much of the implementation.
[Portfolio](https://kiranchandy.framer.website) · [LinkedIn](https://www.linkedin.com/in/kiran-chandy/)
