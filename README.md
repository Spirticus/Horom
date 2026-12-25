# Horom! (Хором!)

Horom! is a party game for 2–10 players. Questions appear on a shared screen, and everyone uses their phone to vote, draw, or write an answer. Play as a pair or with a group of friends. Choose 6, 8, or 12 rounds per game.

**[Download Horom! for Windows, Linux, and macOS](https://github.com/Spirticus/Horom/raw/refs/heads/main/HoromGame.zip)** · [Terms of Use](LICENSE.txt)

## What’s new in version 2

- The host can choose Ukrainian, English, or Russian on the home screen. The language changes for everyone in the room.
- Each language has its own question file. To customize the questions, edit `questions_uk.txt`, `questions_en.txt`, or `questions_ru.txt`, save the file in UTF-8, and restart the game.

## Getting started

1. Connect the computer and all phones to the same home network. The computer can connect to the router over Wi-Fi or Ethernet.
2. Extract all the files from `HoromGame.zip` and open the `Horom` folder. You’ll need the [latest LTS version of Node.js](https://nodejs.org/) on the computer. Each phone just needs a web browser.
3. On Windows, double-click `START.cmd`. On Linux or macOS, open a terminal in the game folder and run `node server.js`.
4. Have each player scan the QR code on the shared screen with their phone. The first player to join becomes the host.
5. To play on a TV, connect the computer to the TV via HDMI or use the TV’s web browser to open the address shown in the startup window.

Horom! automatically detects your computer’s local network address when it starts. If it picks the wrong network adapter, stop the server. On Windows, run `NETWORK.cmd`. On Linux or macOS, run `node server.js --choose` in the game folder.

The archive includes a network setup guide (`Сеть.txt`) and the game rules (`Как-играть.txt`), both in Russian.

## Support the game

To support the developer, tap the name of a payment service on your phone. On the shared screen, select the button next to the service name to display a QR code.

Contributions are optional. All rounds and rematches are free. You only need an internet connection to visit the support page.

## Privacy and local storage

The game uses HTTP over your local network, so play on a network you trust. The room code is visible on the shared screen.

The server never saves player names, answers, drawings, or selfies to disk. To reduce repeats, it saves only the IDs of built-in prompts on the computer.

Sound and graphics run locally. To hear questions read aloud, you’ll need a voice for the selected language installed on your device.

Horom! is free for personal use. [Terms of Use](LICENSE.txt). Created with help from ChatGPT.

## Verify the download

SHA-256 checksum for `HoromGame.zip`

`a574ba66e0f727c1a7e5912a890a547645816aa0f62997708f605e3b3c672009`
