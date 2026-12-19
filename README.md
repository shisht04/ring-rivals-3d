# Ring Rivals 3D

A small online 1v1 wrestling game I built to play with a friend from our phones. No download, no account, no server of mine running anywhere. One player creates a room, gets a 5 letter code, and the other player joins with that code. You can also just practice against the AI if nobody is around.

Everything is in one file, `index.html`. It uses Three.js for the 3D ring and MQTT.js for the connection. The host player's browser runs the match simulation and streams the state to the guest about 20 times a second, and the guest sends back their inputs. Those messages relay through a free public MQTT broker over secure WebSockets, so there is no account and no server of mine to run. That is the whole architecture, which is why it can live on plain static hosting like GitHub Pages for free.

## How to play

1. Enter your wrestler name (it is remembered on your device).
2. Tap **Create Room** and send the code or the invite link to your friend, or tap **Join Room** and enter their code. Opening an invite link fills the code in for you.
3. The match starts as soon as both players are in.

Win by pinfall, by KO, or by having more health left when the 3 minute timer runs out. Punch and throw to drain health and fill your gold finisher meter. When the meter is full, get close and use your finisher to put your rival down for a while, then stand next to them and pin. If you are the one being pinned, mash PUNCH and BLOCK to kick out. The healthier you are, the easier the kickout is. Below a certain point, you are just not getting up.

## Controls

Phone: left joystick to move, buttons on the right for PUNCH, THROW, BLOCK, PIN and FINISHER. The finisher button lights up gold when it is ready.

Keyboard: WASD or arrow keys to move, J to punch, K to throw, L to block (hold it), U or Space for the finisher, I or Enter to pin.

## Honest limitations

Multiplayer messages relay through a free public MQTT broker (the game tries two of them, EMQX and HiveMQ, and the host listens on both so the guest can use whichever works). A relay is used on purpose: direct peer to peer connections often fail between two phones on mobile data because of carrier NAT, while a relay works almost everywhere. Only your wrestler name and the game state pass through the broker, nothing else. Anyone who knows your room code could in principle join or watch that room, so treat the code like an invite and only share it with your opponent.

Public brokers come with no uptime guarantee. Occasionally a match may fail to connect, or a broker may drop mid match. If joining fails, the game says so within about 20 seconds instead of spinning forever, and simply trying again usually works. Switching one phone between Wi-Fi and mobile data can also help. Practice mode against the AI always works, since it needs no broker at all.

The guest also sees the match through state snapshots, so on a laggy connection their view can feel a fraction of a second behind. The host always has the true state of the match.

## Running it

Open `index.html` in any modern browser, or drop the folder on GitHub Pages or any static host. It needs internet access for the Three.js and MQTT.js libraries from CDN, and for the connection to the public MQTT relay. Practice mode only needs the libraries to load once.
