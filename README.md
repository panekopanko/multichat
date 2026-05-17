# panekopankomultichat

Purple/pink hacker-aesthetic chat overlay for OBS.  
Shows Twitch and YouTube chat in the same feed, with sticky info widgets controlled directly from chat.  
Powered by Streamer.bot — no StreamElements account needed.

---

## Requirements

- [Streamer.bot](https://streamer.bot) running and connected to your Twitch account
- Streamer.bot **WebSocket server** on (port 8080 by default)  
  → Servers/Clients → WebSocket Server → **Auto Start**
- The `chatoverlay` folder served over HTTP  
  → Servers/Clients → HTTP Server → enable and point it at the parent folder  
  → files will be at `http://127.0.0.1:7474/chatoverlay/`

---

## OBS setup

Add a **Browser Source**:

| Setting | Value |
|---|---|
| URL | `http://127.0.0.1:7474/chatoverlay/panekopankomultichat/index.html` |
| Width | `1920` |
| Height | `1080` |
| Shutdown source when not visible | ✓ |

---

## Spotify bar

A live now-playing widget sits pinned above the chat column and updates automatically when a song changes.

**Setup**

1. Import tawmae's Spotify & SB actions into Streamer.bot — full guide at [tawmae.xyz/spotify-and-sb#setup](https://tawmae.xyz/spotify-and-sb#setup)
2. Connect your Spotify account via the Settings action in Streamer.bot
3. Done — the bar appears and updates on its own

**Toggle from chat** (mods and broadcaster):

```
!spotify          toggle on/off
!spotify on
!spotify off
```

**Config** (in the `spotify` block in `index.html`):

| Key | Default | What it does |
|---|---|---|
| `enabled` | `true` | Set `false` to disable the bar entirely |
| `url` | tawmae style 1 | Swap to any other tawmae style URL |
| `address` | `127.0.0.1` | Streamer.bot host |
| `port` | `8080` | Streamer.bot WebSocket port |
| `password` | `''` | WebSocket password if you set one |

---

## Chat commands

Mods and the broadcaster can control the overlay from Twitch chat.  
Who can use commands is set by `commandRole` in CONFIG:  
`2` = VIP+ &nbsp;|&nbsp; `3` = mods and broadcaster (default) &nbsp;|&nbsp; `4` = broadcaster only

---

### `!announce` — pinned banner

```
!announce Stream starting soon!
!announce clear
```

---

### `!mission` — goal or mission statement

```
!mission Reach 100 followers today
!mission clear
```

---

### `!seg` — next segment

```
!seg Chill gaming then ranked
!seg clear
```

---

### `!todo` — to-do list

Items can be referenced by their number **or** by any part of the text.

```
!todo add Fix the audio
!todo add Update overlays
!todo done 1              mark item 1 done (by number)
!todo done audio          mark item containing "audio" done (by text)
!todo undone 1            uncheck
!todo remove 2            delete item 2
!todo remove overlays     delete by text
!todo clear               wipe the whole list
```

---

### `!poll` — live poll

Separate the question from each option with `|`. Viewers vote by typing the option number in chat. One vote per viewer.

```
!poll Favourite game? | Minecraft | Valorant | Rust
!poll clear
```

Viewers type `1`, `2`, or `3` to vote.

---

### `!timer` — countdown timer

Accepts a duration as `minutes`, `minutes:seconds`, or `hours:minutes:seconds`.  
Multiple timers can run at once. When a timer hits zero it flashes gold, then disappears.

```
!timer Break 5
!timer Raid 1:30
!timer Long 1:00:00
!timer stop Break         remove one timer by name
!timer clear              remove all timers
```

---

### `!song` — manual now-playing card

Use this if Spotify isn't set up — shows a simple song card above the chat.  
Separate the title and artist with ` - `.

```
!song Cruel Summer - Taylor Swift
!song clear
```

---

## YouTube chat

When Streamer.bot is connected to YouTube, YouTube messages appear in the same column as Twitch chat with a red **yt** chip, or a green **member** chip for channel members.

**Events shown:**

| Event | What appears |
|---|---|
| Chat message | Message with **yt** / **member** chip |
| Super Chat | Alert with amount and message |
| New member | "just became a member" alert |
| Member milestone | Month count alert |

**Setup:**  
Streamer.bot → Platforms → YouTube → connect your account and set your livestream video ID.  
No changes needed in the overlay — it picks up YouTube events automatically.

**To show YouTube chat only in the separate panel** (left side), set `youtubeStreamerbot: false` in CONFIG. To show it in both, leave it as `true`.

---

## Configuration

Open `index.html` in any text editor. All settings are in the `CONFIG` block near the top of the file.  
After saving, right-click the Browser Source in OBS → **Refresh Cache of Current Page**.

**Common settings:**

| Setting | What it controls |
|---|---|
| `chatWidth` | Width of the chat column in px |
| `chatRight` / `chatBottom` | Position from the edge of the canvas |
| `maxMessages` | How many messages stay on screen at once |
| `font` | Any Google Font name |
| `fontSize` | Message text size in px |
| `enterAnim` | Entry animation: `bounce` `slide` `fade` `pop` `glitch` `scan` `drop` |
| `twitchUserId` | Your numeric Twitch user ID (enables channel emotes via 7TV) |
| `modules.commandRole` | Who can use `!` commands (`2`=VIP+ `3`=mod+ `4`=broadcaster) |
| `spotify.enabled` | Show or hide the Spotify bar |
| `colors.*` | All colours — hex strings |

---

## Alert images

Drop image files (PNG, GIF, WebP) into the `alerts/` folder, then run `alerts/build-manifest.ps1` (right-click → Run with PowerShell).

Images are picked at random and shown above follow, sub, resub, and gift alerts.

To use a specific list instead of auto-discovery, set `images` in CONFIG:

```js
alertImages: {
  folder: 'alerts',
  images: ['hype.png', 'pog.gif'],
},
```

---

## Testing without OBS

Open `index.html` in Chrome or Firefox, then open DevTools (F12) and use the `sim` object in the console.

**Simulate chat events:**

```js
sim.chat()                              // random message
sim.chat('Alice', 'hello!', 'mod')      // name / message / role
sim.chat('Bob', 'hi', 'sub')
sim.follow()
sim.sub('Alice', 2000)                  // tier-2 sub
sim.resub('Bob', 12)                    // 12-month resub
sim.gift('Alice', 3)                    // 3 gift subs
sim.cheer('Alice', 500)                 // 500 bits
sim.raid('BigStreamer', 150)
sim.redeem('Alice', 'Hydrate!', 500)
sim.spam()                              // 6 rapid messages
sim.all()                               // one of every type
```

**Simulate YouTube events:**

```js
sim.ytChat('Alice', 'hello from YouTube!')
sim.ytChat('Alice', 'member message', true)
sim.ytSuperchat('Bob', 20, 'USD ', 'great stream')
sim.ytMember('Carol', 'Super Fan')
```

**Simulate widget commands:**

```js
sim.mod('announce Stream starting soon!')
sim.mod('announce clear')
sim.mod('mission Reach 100 followers')
sim.mod('seg Chill gaming')
sim.mod('todo add Fix the audio')
sim.mod('todo done 1')
sim.mod('todo clear')
sim.mod('poll Best game? | Minecraft | Rust | Valorant')
sim.mod('poll clear')
sim.mod('timer Break 5')
sim.mod('timer clear')
sim.mod('song Cruel Summer - Taylor Swift')
sim.mod('song clear')
sim.mod('spotify on')
sim.mod('spotify off')
```

**Keyboard shortcuts** (focus the overlay page first):

| Key | Action |
|---|---|
| Alt+1 | Random chat message |
| Alt+2 | Follow alert |
| Alt+3 | New sub |
| Alt+4 | Resub |
| Alt+5 | Gift sub |
| Alt+6 | Cheer |
| Alt+7 | Raid |
| Alt+8 | Channel point redeem |
| Alt+0 | 6 rapid messages |
| Alt+9 | One of every event type |
