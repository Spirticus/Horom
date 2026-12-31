# Horom! (Хором!)

Horom! is a **free party game for 2–10 players**. Play in **English, Ukrainian, Czech, or Russian**. Run the game on a computer with Node.js. Show the questions on its screen or on a TV. Players scan a QR code to join in their phone’s browser. No console, account, or mobile app required.

**[Download Horom! for Windows, Linux, and macOS](https://github.com/Spirticus/Horom/raw/refs/heads/main/HoromGame.zip)** · [Terms of Use](LICENSE.txt) · [Verify the download](#verify-the-download)

**Android (Termux)** — Horom! has also been launched successfully on an Android tablet using Termux. Joining a tablet-hosted game from other devices via QR code has yet to be verified.

## How to play

- **Pick a player.** Vote for whoever fits the prompt best. You can even vote for yourself.
- **Read minds.** One player chooses between two options. Everyone else tries to guess what that player picked.
- **Creative rounds.** Draw a penguin on a first date, name a taxi service that picks you up yesterday, or pose for a selfie. Then vote for your favorite entry.

With **two players**, see how often your answers match. With **3–10 players**, the highest score wins.

Games start with **12 rounds**, with drawings, captions, and selfies enabled. In **Settings**, the host can choose 6, 8, or 12 rounds and add custom questions. The selfie round has its own switch, so you can keep drawings and captions enabled without asking anyone for a photo.

## Getting started

1. **Set up the computer.** Install [Node.js LTS](https://nodejs.org/), extract `HoromGame.zip`, and open the `Horom` folder. Connect the computer and all phones to the same home network.
2. **Start the game.** On Windows, double-click `START.cmd`. On Linux or macOS, open a terminal in the game folder and run `node server.js`. Keep the terminal window open while you play.
3. **Choose a screen.** If the game doesn’t open automatically, copy the first address from the terminal into the computer’s browser. For a TV, use an HDMI cable or open the address labeled `На телевизоре` in the TV’s browser.
4. **Choose a language.** The game starts in Ukrainian. Select the UK flag in the lobby for English. The language changes for everyone.
5. **Join and play.** Scan the QR code with each phone, enter a nickname, and pick an avatar. The first player to join becomes the host and can start the game once at least two players have joined.

Horom! automatically detects your computer’s local network address when it starts. If it picks the wrong network adapter, stop the server. On Windows, run `NETWORK.cmd`. On Linux or macOS, run `node server.js --choose` in the game folder.

## Languages and custom questions in version 2

The host can change the language in the lobby before each game. This switches both the interface and the built-in prompts. Custom questions stay in the language you wrote them in.

Each language has the same **839 cards** in the same order. The set includes 239 player prompts, 200 two-choice questions, 250 writing prompts, 90 drawing prompts, and 60 selfie challenges.

Open `Horom/questions/` to edit the question sets. The `Horom/information/` folder contains a quick start guide, rulebook, network guide, and license for each language.

| Language | Cards | Questions | Quick start | How to play | Network setup | License |
| --- | ---: | --- | --- | --- | --- | --- |
| 🇺🇦 Ukrainian | 839 | `questions_uk.txt` | `README_uk.md` | `Як-грати_uk.txt` | `Мережа_uk.txt` | `LICENSE_uk.txt` |
| 🇨🇿 Czech | 839 | `questions_cs.txt` | `README_cs.md` | `Jak-hrat_cs.txt` | `Sit_cs.txt` | `LICENSE_cs.txt` |
| 🇬🇧 English | 839 | `questions_en.txt` | `README_en.md` | `How-to-play_en.txt` | `Network_en.txt` | `LICENSE_en.txt` |
| 🇷🇺 Russian | 839 | `questions_ru.txt` | `README.md` | `Как-играть.txt` | `Сеть.txt` | `LICENSE.txt` |

To customize the questions, edit the file for your language in a plain text editor. Keep the section headings, put one card on each line, save the file in UTF-8, and restart the game.

## Support the game

To support the developer, tap the name of a payment service on your phone. On the shared screen, select the button next to the service name to display a QR code.

Contributions are optional. All rounds and rematches are free. You only need an internet connection to visit the support page.

## Privacy and local storage

The game uses HTTP over your local network, so play on a network you trust. The room code is visible on the shared screen.

The server never saves player names, answers, drawings, or selfies to disk. To reduce repeats, it saves only the IDs of built-in prompts on the computer.

Sound and graphics run locally. To hear questions read aloud, the browser on the shared screen must support a local voice for the selected language.

Horom! is free for personal use. [Terms of Use](LICENSE.txt). Created with help from ChatGPT.

## Verify the download

The SHA-256 checksum of `HoromGame.zip` from the `main` branch or the [version 2 release](https://github.com/Spirticus/Horom/releases/tag/v2.0.0) should match the value below.

`7b210590c232551f4b9cc210596a768b7a98c35c81e3acb0a68663fc24175853`
