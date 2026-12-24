# Clean Ops T7

A patch for the Multiplayer of Call of Duty: Black Ops III (Steam). It also runs in Zombies and Campaign.

Clean Ops protects you from exploits, removes known cheaters from public matches, and lets players host public lobbies themselves.

Please be aware that Clean Ops T7 is not an open source tool.

Visit our website [cleanops.dev](https://cleanops.dev), or join our [Discord](https://discord.gg/3hR2ffzhfV) for support and more information!

## Features

- [P2P Hosting](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#p2p-hosting): host public lobbies on your own PC, every player can join
- [Session Browser](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#sessions): find official servers and P2P lobbies, join with one click
- [Automatic Cheater Removal](https://github.com/notnightwolf/cleanopsT7/wiki/General-and-Technical-Information#automatic-cheater-removal): removes confirmed cheaters from public matches
- [Exploit Patching](https://github.com/notnightwolf/cleanopsT7/wiki/General-and-Technical-Information#exploit-patching): blocks known exploits that crash, kick or attack you
- [IP-Spoofing](https://github.com/notnightwolf/cleanopsT7/wiki/General-and-Technical-Information#ip-spoofing): hides your IP address from other players
- [Report System](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#reporting-a-player): report cheaters while you play
- [Join Approval](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#join-requests): decide who gets into your party and lobby
- [Stats Protection](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#stats-protection): a malicious host can't ruin your stats
- [Performance Fixes](https://github.com/notnightwolf/cleanopsT7/wiki/General-and-Technical-Information#performance-fixes): fixes FPS drops of the game
- [More tools](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#tools): FOV, Black Market, Custom Games, Theater and Profile Snapshot
- Full controller support

## Windows & Linux Installation

- Download the `d3d11.dll` from [cleanops.dev](https://cleanops.dev) or [directly from GitHub](https://raw.githubusercontent.com/notnightwolf/cleanopsT7/main/d3d11.dll).
- Move the `d3d11.dll` into your Black Ops 3 directory (usually located in `C:\Program Files (x86)\Steam\steamapps\common\Call of Duty Black Ops III`).
  
  <sub>Tip: Right-click the game in Steam > Manage > Browse local files.</sub>
- Launch the game through **Steam** as you normally would. The Clean Ops menu opens by itself, later you open it with `Insert`. Updates install themselves at the start.

  - **Linux Note:** If Clean Ops doesn't load, set your Steam Launch Options to: 
  `WINEDLLOVERRIDES="d3d11=n,b" %command%`.

  Watch our quick video guide here: <sub>_Click Image for YouTube Redirect_</sub> [![1770315937961~2(1)](https://github.com/user-attachments/assets/582de237-01fe-42ce-a95d-e417e3debbb3)](https://youtu.be/OsUntxCPDSo)

## Uninstallation & Disabling

If you need to disable Clean Ops or remove it entirely:

-  **Temporary Disable (Vanilla Mode):** Hold the **Shift** key right after you start the game through Steam, until a message about Vanilla Mode appears. Clean Ops isn't loaded for this session, so you aren't protected.

-  **Disable:** While the game is **not** running, rename the `d3d11.dll` in your game folder, for example to `d3d11.dll.disabled`. Name it `d3d11.dll` again to turn Clean Ops back on.

-  **Manual Removal:** While Call of Duty: Black Ops 3 is **not** running, navigate to your game's root directory (e.g., `C:\Program Files (x86)\Steam\steamapps\common\Call of Duty Black Ops III`) and delete the `d3d11.dll` file.

    - **Note:** The `cleanops` folder with your settings and logs stays there. It does nothing without the `d3d11.dll`, you can delete it too.

## Documentation

- [The Clean Ops Menu](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface): every tab and setting explained
- [About Clean Ops](https://github.com/notnightwolf/cleanopsT7/wiki/General-and-Technical-Information): what it does and how it protects you
- [Frequently Asked Questions](https://github.com/notnightwolf/cleanopsT7/wiki/Frequently-Asked-Questions): help with problems, reports and bans

[Terms of Service](https://cleanops.dev/documents/tos.html) and [Privacy Policy](https://cleanops.dev/documents/gdpr.html)

## Credits
- boat
- shiversoftdev
- WNTD
- Scropts
- momo5502

