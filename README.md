<p align="center"><img src="docs/banner.png" alt="HT Toolkit" width="100%"></p>

<p align="center">
  <a href="https://github.com/gavostar/HT-Toolkit/releases/latest/download/HT-Toolkit.dmg"><b>⬇&nbsp; Download HT Toolkit for Mac</b></a>
  &nbsp;·&nbsp; macOS 12 or later on Apple silicon, macOS 13 or later on Intel
  <br><sub>One app installs and updates everything below. Free to use; the HT Captions app needs an account, made with an invite code. The plugins and apps need Apple silicon (M1 and newer) and macOS 14 or later.</sub>
</p>

---

## Plugins

Panels for **After Effects** and **Premiere Pro**. HT Toolkit installs them; open them from **Window › Extensions**.

### <img src="docs/icons/aieditor.png" width="28" align="top">&nbsp; HT AI Editor
`After Effects` `Premiere Pro` `Claude`

Lets **Claude** work inside your project: it looks at the timeline and the picture, then cuts, trims, removes silences, adds effects, colour, LUTs, text, keyframes and markers, sets audio levels, exports and reframes. It can **transcribe your timeline on your Mac** to cut by what is said or line shots up with a voiceover. Every change can be undone.

- **In Premiere Pro** it focuses on timing: cutting by speech, pacing, transitions, audio, captions tracks and shot-change detection.
- **In After Effects** it focuses on animation: layers, shapes, masks, expressions, track mattes, text styling and animation presets.
- When the other app does a part better, Claude says so and hands it over: an animation made in After Effects comes back into Premiere as a live **Dynamic Link** comp.
- When you ask for a LUT without saying which, Claude asks you: which one, and whether to find it in your files or let you pick it.

### <img src="docs/icons/multiwav.png" width="28" align="top">&nbsp; HT MultiWav
`After Effects` `Premiere Pro`

Paste a YouTube, Spotify, Instagram or TikTok link and get WAV, MP3 or MP4, imported straight into a bin. Videos are converted so Premiere can edit them. **Add to Timeline** (Premiere) or **Add to Composition** (After Effects) puts the download at the playhead.

> The **HT Captions panel** for After Effects and Premiere Pro is retired: captions are made in the HT Captions app below, which does everything the panel did and more. If you still have the panel, HT Toolkit offers to remove it.

## Apps

Mac apps that work on their own, no Adobe app needed. Install them from the **Apps** section of HT Toolkit.

### <img src="docs/icons/captions.png" width="28" align="top">&nbsp; HT Captions
`Mac app` `ElevenLabs` `Claude`

Animated captions for any **finished video**, in any language, transcribed **on your Mac** or with **ElevenLabs**, with word-level timing. It can ignore music and sound effects and tell speakers apart, numbers are written as digits, and an optional AI check with Claude tidies names and tricky words. Drop a video in and follow the four steps at the side: **Brand**, **Transcription**, **Edit** and **Style**. Fix words and their timing on the timeline, split and join captions, and drag them where you want them in the picture. Safe-zone guides for TikTok, Reels and Shorts help with placement.

Six animations: static, pop-in, karaoke, bounce, typewriter and appear, each with or without the spoken word highlighted. The captions can float gently up and down, and any key word can have a colour of its own. Add a box behind the lines or the spoken word (it glides from word to word), a stroke, a shadow or motion blur. **Brand templates** keep a brand's names and terms (written exactly as you set them), its caption style, where the captions sit and how they break into lines, one click to switch, and you can share them as `.htbrand` files. Before any video is open, sample captions play on a loop, so you can build styles and brand templates first. Light and dark, with keyboard shortcuts you can change, and skins for the app itself: Clean for everyone, and Howl, Case Hardened and Fade, which the author opens for chosen accounts.

Then export:
- an **MP4** (H.264 + AAC) that plays on Mac, Windows, phones and the web
- or the **captions alone** as a transparent ProRes 4444 overlay
- or an **SRT** subtitle file

<p align="center"><img src="docs/captions-editor.png" alt="The HT Captions app: a video with captions, the timeline and the Style step" width="100%"></p>

**Claude can work in it.** In HT Captions, open **Settings › Claude** and click **Connect**. Then ask Claude to transcribe a whole folder of videos, save work files, make brands, change the layout, fix, split and move captions, and export. Claude works in the open app, so you see every change, and it never sees your API keys.

**You need an account.** HT Captions opens after you sign in. To register you need an **invite code** from the author, plus your name, email and a password. Signing in needs an internet connection; your videos stay on your Mac. Your name, photo and password are under the round button at the top right.

<p align="center"><img src="docs/captions-signin.png" alt="HT Captions: sign in or register with an invite code" width="100%"></p>

## Ask Claude to edit for you

Install **HT AI Editor**, connect it to [Claude](https://claude.ai/download) from HT Toolkit, keep the panel open (**Window › Extensions › HT AI Editor**), and ask in plain words.

There's no fixed list of things it can do. Claude has the tools to do most of what you'd do by hand in Premiere Pro and After Effects, and it can write a script for the rest. What you get depends on how well you describe it: say what the edit is for, how long it should be, what to keep and what to cut, the look you want, and ask to see the plan first for bigger jobs. A vague request gets a guess; a clear one gets your edit. A few things people ask:

| | Try asking |
|---|---|
| ✂️ **Cut by what's said** | *"Transcribe my sequence and cut out the retakes, the ums and pauses longer than half a second."* |
| 🎙️ **Match a voiceover** | *"Lay the B-roll from the B-roll bin over my voiceover so each shot lands on the words it shows."* |
| 🔇 **Clean up silences** | *"Remove every silence longer than 0.6 s on the interview track."* |
| 🎬 **Rough cut** | *"Make a 60-second teaser from the footage in this project. Show me the plan first."* |
| 🎨 **Colour match** | *"Match the colour of every clip to the first shot on V1."* |
| 🎞️ **Apply a LUT** | *"Put the S-Log3 to Rec.709 LUT from my Downloads on all the clips on V1."* |
| ✨ **Animate** | *"In After Effects, add an animated lower third with her name at 0:12, then bring it into my Premiere edit."* |
| 📱 **Make it vertical** | *"Make a 9:16 version of this sequence and keep the speaker in frame."* |
| ⭐ **Highlights** | *"Find the three best 45-second moments for reels."* |
| 🔎 **Find a moment** | *"Where does she say 'pricing'? Put a marker there."* |

The most common ones (rough cut, clean up silences, cut by what's said, make it vertical) are also built-in prompts in the HT AI Editor panel (copy them with one click) and in Claude's prompt menu.

## Install

HT Toolkit isn't from the App Store, so the first time you open it macOS asks you to confirm it. That takes a minute, once. Updates open normally.

### 1. Drag HT Toolkit into Applications
Download **[HT-Toolkit.dmg](https://github.com/gavostar/HT-Toolkit/releases/latest/download/HT-Toolkit.dmg)**, open it and drag **HT Toolkit** onto **Applications**.

<p align="center"><img src="docs/install/1-dmg.png" alt="Drag HT Toolkit to Applications" width="360"></p>

### 2. Open it and click Done
Open **HT Toolkit** from Applications. macOS says it couldn't verify the app: click **Done**, not *Move to Bin*.

<p align="center"><img src="docs/install/2-not-opened.png" alt="&quot;HT Toolkit&quot; Not Opened: click Done" width="300"></p>

### 3. Go to Privacy & Security
Open **System Settings** and choose **Privacy & Security** in the sidebar.

<p align="center"><img src="docs/install/3-privacy-security.png" alt="System Settings, Privacy & Security" width="560"></p>

### 4. Click Open Anyway
Scroll down to **Security**. Next to *"HT Toolkit" was blocked to protect your Mac*, click **Open Anyway**.

<p align="center"><img src="docs/install/4-open-anyway.png" alt="Open Anyway next to HT Toolkit" width="560"></p>

### 5. Confirm
Click **Open Anyway** once more, then enter your password or use Touch ID. HT Toolkit opens, and from now on it opens like any other app.

<p align="center"><img src="docs/install/5-confirm.png" alt="Open &quot;HT Toolkit&quot;? Click Open Anyway" width="300"></p>

### 6. Install the plugins and apps
In HT Toolkit:
- Pick **After Effects** or **Premiere Pro** and click **Install All**. Restart that app and open the panels from **Window › Extensions**.
- For HT AI Editor, open **Claude** and click **Connect** for each app. Claude asks you to confirm.
- For the HT Captions app, click **Install** under **Apps**, then open it and register with your invite code.

On an Intel Mac, or before macOS 14, HT Toolkit opens and says that the plugins and apps can't be installed on that Mac yet.

The first transcription downloads the speech models (about 3 GB) once.

## Updates

HT Toolkit checks for new versions itself and shows **Update** when one is out. The panels show a notice too. **Update All** updates the plugins, the Claude connectors and the HT Captions app in one go.

## Languages

English, Deutsch, Slovenčina, Čeština, Magyar and Español. Pick yours at the top of HT Toolkit, and every panel and the HT Captions app follow it. Captions can be made in any language Whisper knows.

## Privacy

By default, transcription, voice isolation and captions run **on your Mac**, and your media is never uploaded. If you pick **ElevenLabs** for transcription or voice isolation, that audio is sent to ElevenLabs with your own key; the optional AI spell-check sends only the caption text to Claude. Your HT Captions account (name, email and a salted hash of your password, never the password itself, and a photo if you add one) is kept in a private store run by the author. HT AI Editor talks to Claude only when you ask Claude to edit, through the Claude app you're signed in to. HT MultiWav downloads only the links you paste.

## Uninstall

In HT Toolkit, open a plugin and click **Uninstall**, or the HT Captions app and **Uninstall**. Then delete HT Toolkit from Applications. Models and settings live in `~/Library/Application Support/HT Toolkit`.

---

<sub>HT Toolkit is made by Gabriel Gavalier. Adobe, After Effects and Premiere Pro are trademarks of Adobe; Claude is a trademark of Anthropic. HT Toolkit isn't affiliated with either.</sub>
