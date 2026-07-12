# 🗣️ Little Talker

A free, single-file speech therapy web app for toddlers who are reluctant to speak. Built for ages 1–3, in **English + हिंदी (Hindi)**. No installs, no accounts, no ads — just open it in a browser.

**Live app:** https://harpreetphp5.github.io/kids-learning/

## Features

- **🃏 Word Flashcards** — 100 first words (body parts, food, animals, vehicles, toys, actions) + 50 Australian animals, with real photos and playful animations (balls bounce, birds fly, fish swim)
- **👄 Real-face lip-sync** — an animated mouth shows *how* to say each word. Add your own child's photo (Parent Corner) and his own face "says" the words; mouth moves in realtime with recorded audio
- **🎓 Teach mode** — models words the way speech therapists do: syllable by syllable ("Ma… ma…"), then slow, then normal, then an expectant pause that listens and celebrates *any* attempt to speak
- **🔍 Find It game** — "Where is the apple?" → tap the right photo → confetti and praise
- **🎈 Say It! game** — the child's *voice* inflates a balloon until it pops. Voice-contingent reward: the classic trick for getting reluctant talkers to vocalize
- **🎵 Sounds** — animal and object sounds (moo, woof, choo-choo, kookaburra laugh)
- **🎙️ Parent voice recording** — record each word in Mama/Papa's voice; toddlers respond far better to familiar voices
- **🌐 One language at a time** — toggle English / हिंदी; words, prompts, and praise all switch
- **🐢 Speed control** — slow mode stretches speech and lip movement for clearer imitation
- **🗣️ Voice remote control** — parents can say "next", "play", "teach", "pop", "hindi" from across the room
- **📱 Mobile friendly** — works on any phone; use "Add to Home Screen" for a full-screen app feel

## Voice commands

Tap the **🎙️ button** in the top bar to turn on voice control (Chrome/Edge). Then say:

| Command | Action |
|---|---|
| "next" / "aage" | next card or new game round |
| "back" / "peeche" | previous card |
| "play" / "repeat" / "bolo" | say the current word again |
| "teach" / "sikhao" | syllable-by-syllable teach mode |
| "pop" / "phodo" | pop the balloon (Say It game) |
| "slow" / "dheere" | slow speech mode |
| "fast" / "normal" / "tez" | normal speed |
| "words", "find", "balloon", "sounds" | switch tabs |
| "hindi" / "english" | switch language |
| "animals" / "first words" | switch word deck |

A small toast confirms each command it hears. Tap 🎙️ again to turn it off.

## How to use

1. Open the link on a phone or computer (Chrome recommended)
2. Tap a card to hear the word and watch the lips — encourage your child to copy
3. Hold the **⚙️ gear for 1 second** to open Parent Corner: add your child's face photo, record your voice for each word, add family photos
4. Aim for short, frequent sessions (5–10 minutes), praise every attempt — even "ba" for ball counts

## Privacy

Everything stays on your device. Photos and voice recordings are stored in the browser (IndexedDB/localStorage) and are never uploaded anywhere. The only network use is loading word photos from Wikipedia/Wikimedia.

## Tech

Single `index.html` — no frameworks, no build step. Uses the Web Speech API (speech synthesis + recognition), MediaRecorder, Web Audio (realtime lip-sync and the balloon game), and IndexedDB. Word photos come from Wikipedia via its public API. The lip-sync face is a friendly cartoon by default; if you add your own child's photo it never leaves your device.

Microphone features (voice recording, balloon game, voice commands) need HTTPS or localhost — GitHub Pages provides HTTPS, so everything works on the live link.

## Note for parents

This app is a practice aid made with love, not medical advice. A limited vocabulary at 18 months is usually within the normal range, but if your child has few words by age 2, consider a professional speech-language evaluation.
