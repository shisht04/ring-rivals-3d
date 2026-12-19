# Ring Rivals 3D

A small online 1v1 wrestling game I built to play with a friend from our phones. No download, no account, no server of mine running anywhere. One player creates a room, gets a 5 letter code, and the other player joins with that code. You can also just practice against the AI if nobody is around.

Everything is in one file, `index.html`. It uses Three.js for the 3D ring and PeerJS for the connection. The host player's browser runs the match simulation and streams the state to the guest about 20 times a second, and the guest sends back their inputs. That is the whole architecture, which is why it can live on plain static hosting like GitHub Pages for free.

## How to play

1. Enter your wrestler name (it is remembered on your device).
2. Tap **Create Room** and send the code or the invite link to your friend, or tap **Join Room** and enter their code. Opening an invite link fills the code in for you.
3. The match starts as soon as both players are in.

Win by pinfall, by KO, or by having more health left when the 3 minute timer runs out. Punch and throw to drain health and fill your gold finisher meter. When the meter is full, get close and use your finisher to put your rival down for a while, then stand next to them and pin. If you are the one being pinned, mash PUNCH and BLOCK to kick out. The healthier you are, the easier the kickout is. Below a certain point, you are just not getting up.

## Controls

Phone: left joystick to move, buttons on the right for PUNCH, THROW, BLOCK, PIN and FINISHER. The finisher button lights up gold when it is ready.

Keyboard: WASD or arrow keys to move, J to punch, K to throw, L to block (hold it), U or Space for the finisher, I or Enter to pin.

## Honest limitations

This is peer to peer over WebRTC, with a free public broker only helping the two browsers find each other. On most home Wi-Fi and mobile data it connects fine, but some strict networks (office or college Wi-Fi, certain NAT setups) can block direct connections, and there is no relay server to fall back on because that would cost money. If a room will not connect, try switching one phone to mobile data. Practice mode against the AI works regardless, since it needs no connection at all.

The guest also sees the match through state snapshots, so on a laggy connection their view can feel a fraction of a second behind. The host always has the true state of the match.

## Running it

Open `index.html` in any modern browser, or drop the folder on GitHub Pages or any static host. It needs internet access for the Three.js and PeerJS libraries from CDN, and for the peer to peer connection itself.
