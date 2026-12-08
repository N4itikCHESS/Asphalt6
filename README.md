# Asphalt6 Adrenaline HTML Racing Game

A single-file HTML racing game built for 240x320 screens (keypad phones, small TFT displays) that also scales up on phones and PCs.
Up to **4 players** can race online from different devices using a 4-letter room code.

Play it: `https://n4itikchess.github.io/Asphalt6/`

## Features
- Wide 4-lane road, 6 tracks, 3 difficulty levels, 1-3 laps.
- 8 different cars to unlock in the garage (a car's colour, shape and handling all differ), plus 6 kinds of traffic: sedan, hatchback, van, lorry, taxi and bus.
- Online multiplayer for up to 4 players with names, colours and a gold star for the host.

## Controls
| Action | Keyboard | Phone keypad | Touch |
|---|---|---|---|
| Steer | Arrow keys / A D | 4 and 6 | pad below the screen |
| Brake | Down / S / Z | 8 | BRAKE button |
| Nitro | Space / Up / X | 5 or 2 | NITRO button |
| Drift | Brake + steer | | |
| Pause / quit | P / Esc / Enter | | pause icon |
| Mute | M | | |

The car accelerates by itself.

On touch phones a control pad appears below the game screen (beside it in landscape), so your thumbs never cover the road. Options > PAD: AUTO / ON / OFF. Keypad phones and PCs get the plain 240x320 screen with no extra cost.

## Multiplayer (up to 4 players)
Works on phones, PCs and also on Cloud Phone apps (for example Nokia 4G's phone): where WebRTC is missing the game switches by itself to a WebSocket relay (free public MQTT brokers, `broker.emqx.io` and `broker.hivemq.com`). Mixed rooms work, so a Cloud Phone can race against Android phones and PCs.

The host is marked with a gold star. Set your look first: MULTIPLAYER > PROFILE lets you choose a name (up to 8 characters), a colour (8 choices) and a car (8 choices). Your choices are saved on your device and shown to the other players in the lobby, above your car during the race, and in the results. If two players pick the same name, the host's game adds the player number to the second one.

1. Everyone opens the same game link on their own device.
2. Host: MULTIPLAYER > HOST GAME. A 4-letter room code appears.
3. Others: MULTIPLAYER > JOIN GAME, enter the code, press JOIN.
4. Host picks track and laps, then presses START (needs 2 or more players).

Each car keeps its own top speed and acceleration, so pick the one you like.

Notes: needs internet on every device. It is peer-to-peer (WebRTC) using the free public PeerJS signalling server, so there is no game server to run. A few mobile networks block direct connections; use Wi-Fi or another network if you see "NO RESPONSE".

## Hosting
No build step. Just serve `index.html` over HTTPS (GitHub Pages works). Opening it from a local file works for single-player only.

## Credits and legal
Fan project. The skyline backdrops, bitmap font, icon and start-up jingle were extracted from the Gameloft J2ME game "Asphalt 6 Adrenaline" and remain the property of Gameloft. The game code is original. Not affiliated with or endorsed by Gameloft. Non-commercial use only. Networking: PeerJS (MIT).
