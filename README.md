# Friday Night Funkin' — Psych Engine LAN PvP (Mobile + PC)

A mobile-and-PC playable build of Friday Night Funkin' based on Psych Engine 1.0.4, with local-network (LAN) PvP mode.
This build includes the base game content up to Weekend 1 (including Tutorial).

About This Project

- Original Friday Night Funkin' created by: ninjamuffin99 (programming), PhantomArcade & evilsk8r (art), and Kawai Sprite (music).
- Psych Engine created by: Shadow Mario and Psych Engine contributors.
- This build/mod: Psych Engine 1.0.4 adapted for Android/mobile controls and extended with a LAN PvP mode (host/join lobby, side selection, survival/immortal modes, shared health bar, real-time ping display, and shared pause sync).

This version is made for playing with another person on the same local network.

# 1. Download

Android (APK)

1. Open the Releases section of this GitHub repository (or the APK file attached in the repo).
2. Download the .apk file.
3. On your Android phone, open the downloaded APK.
4. If Android asks for permission, allow installation from your browser/file manager ("Install unknown apps").
5. Install the game and launch Psych Engine.

PC (Windows, from source folder)

1. Download this repository as a ZIP (Code → Download ZIP) or clone it.
2. Extract the archive.
3. Download/open the project files (everything except the APK is the source/project content).
4. Run the Windows executable (PsychEngine.exe) from the Windows build folder.
5. If Windows SmartScreen appears, click More info → Run anyway (only if you trust this build/source).

You can also build the project yourself from source (Haxe/Lime/OpenFL + Psych Engine 1.0.4 setup).

# 2. How to Play (Normal)

1. Launch the game.
2. On mobile, use the on-screen controls (touch). On PC, use keyboard controls.
3. Choose a mode from the main menu (Story/Freeplay, etc.) and play songs.
4. The game content goes up to Weekend 1 (including Tutorial).

# 3. How to Play LAN PvP (Detailed Tutorial)

IMPORTANT (READ THIS)

THIS GAME SUPPORTS ONLY LOCAL NETWORK (LAN) PLAY.

YOU CANNOT PLAY OVER THE INTERNET / FROM FAR AWAY.

BOTH PLAYERS MUST BE ON THE SAME LOCAL NETWORK (SAME WI-FI / SAME HOTSPOT).

What You Need

- 2 devices (Android phone + Android phone, phone + PC, or PC + PC).
- Both devices connected to the same local network:
  - same Wi-Fi router, or
  - one phone's hotspot (the other device connects to it).
- Internet access is not required.
- The game installed/opened on both devices.

Step-by-Step: Host a Game

1. Open the game on both devices.
2. On the Host device, go to Main Menu → LAN MULTIPLAYER.
3. Select HOST GAME.
4. Choose your settings:
   - Your side: BOYFRIEND or OPPONENT (the side you will play).
   - Mode: SURVIVAL or IMMORTAL.
   - Song and Difficulty.
5. Check the Room Code and Port shown on screen.
6. Press CREATE LOBBY.
7. Wait in the lobby until the second player joins.

Step-by-Step: Join a Game

1. On the Client device, go to Main Menu → LAN MULTIPLAYER.
2. Select JOIN GAME.
3. Enter the host information:
   - HOST IP (local IP of the host device),
   - CODE (room code shown by host),
   - PORT (port shown by host).
4. If the host appears in the discovered hosts list, you can select it.
5. Press JOIN LOBBY.
6. Wait in the lobby.

Lobby and Start

1. When both players are connected, the lobby will show that the other player joined.
2. Both players must press READY.
3. After both are ready, the host starts the match and the song begins for both players.
4. The client is automatically assigned the opposite side of the host.

How PvP Works

- Each player plays their own side/notes.
- You can choose which side to play (Boyfriend side or Opponent side).
- The game uses a shared health/tug-of-war system during the match.
- Real ping (ms) is shown during gameplay (bottom-left), so you can see network delay.

Game Modes

- SURVIVAL: If a player's health runs out, that player loses (death/KO).
- IMMORTAL: Players do not die from health drain. The winner is decided by score/performance.

Win Conditions

- Survival mode: the player who survives wins; the player who dies loses.
- Immortal mode / song end: winner is decided by score (higher score wins).
- The result screen shows winner/lose status, scores, misses, and mode.

Pause (LAN)

- Pause is shared in LAN mode.
- If one player pauses, the game pauses for both players.
- Only the player who paused can resume.

# 4. Controls

Mobile (Android)

- Tap the on-screen arrows/receptors during gameplay.
- Use on-screen buttons for menu navigation (and pause during song).

PC

- Use keyboard controls (default Psych Engine/FNF controls).
- Use Enter/Accept and Back/Escape in menus.

# 5. Notes / Troubleshooting

- If players cannot connect, make sure both devices are on the same Wi-Fi/local network.
- Disable VPN if it interferes with local connections.
- On some networks, device discovery may not show the host automatically; enter IP/code/port manually.
- For best sync, use a stable local Wi-Fi network.
- This is a LAN/local play project: no online matchmaking and no internet long-distance play.

# 6. Credits

- Friday Night Funkin': ninjamuffin99, PhantomArcade, evilsk8r, Kawai Sprite.
- Psych Engine (1.0.4 base): Shadow Mario and contributors.
- LAN PvP / Mobile adaptation (this build): repository author/maintainer and contributors of this repository.
