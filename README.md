<p align="center"><img src="images/banner.png" alt="Nightfall: Outpost" width="480"></p>

# Nightfall: Outpost

Builds of Nightfall: Outpost for Android TV (NVIDIA Shield).

![Gameplay](images/gameplay.png)

## Installation (NVIDIA Shield / Android TV)

You only do this once. After that, the game keeps itself up to date.

Works on every NVIDIA Shield TV model, including the 2019 tube-shaped Shield TV. You need about **400 MB** of free space (Settings > Device Preferences > Storage).

### 1. Install the Downloader app

1. On the Shield, open the **Google Play Store**.
2. Search for **Downloader** (the orange app by AFTVnews) and install it.

### 2. Allow Downloader to install apps

1. Open **Settings** > **Device Preferences** > **Security & restrictions** > **Unknown sources**.
2. Turn **Downloader** on.

### 3. Download and install the game

1. Open **Downloader**. Allow it access to files if it asks.
2. In the address box, type this link and press **Go**:

   ```
   https://github.com/dennis-oleary/nightfall/releases/latest/download/NightfallOutpost.apk
   ```

   The link is case-sensitive (capital **N** and **O** in `NightfallOutpost`). Easier: type just `github.com/dennis-oleary/nightfall` to open this page in Downloader's browser, scroll down and select the **NightfallOutpost.apk** link.
3. The download is about **150 MB**. When it finishes, select **Install**, then **Done**.
4. If you see **Blocked by Play Protect**, select **More details** > **Install anyway**. Google shows this for apps that don't come from the Play Store.
5. Optional: in Downloader, choose **Delete** to remove the installer file and free up space.

### 4. Play

Find **Nightfall: Outpost** in your apps row (or **Settings** > **Apps** if your home screen doesn't show it) and launch it. Connect a controller and press **A** to join.

## How to play

Survive as many rounds of zombies as you can. Each round brings more zombies, and they get tougher and faster. You start in the bunker with a P9 Sidearm and 500 points.

### The map

| Area | How to get in | What's there |
|---|---|---|
| **Bunker** | Starting room | Ranger and Kestrel wall weapons, Quick Hands, Second Wind |
| **Yard** | Clear the debris: **750** | Breacher wall weapon, Iron Hide, Fleet Foot |
| **Lab** | Clear the debris: **1000** | Viper wall weapon, Rapid Fire, the Forge, the **power switch** |

Turn on the power in the lab. Most perks and the Forge don't work until you do.

### Earning points

| Action | Points |
|---|---|
| Hitting a zombie | 10 |
| Kill | 60 |
| Headshot kill | 100 |
| Knife kill | 130 |
| Rebuilding a window board | 10 (up to 500 per round) |
| Reviving a teammate | 100 |

### Wall weapons

Walk up to a weapon outline on a wall and press **X** (keyboard **F**). Buying a weapon you already have refills its ammo for half price.

| Weapon | Cost | Where | Type |
|---|---|---|---|
| R-14 Ranger | 500 | Bunker | Rifle, shots go through one zombie |
| Kestrel SMG | 1000 | Bunker | Fast automatic |
| Breacher 12g | 1200 | Yard | Shotgun |
| Viper AR | 1400 | Lab | Automatic rifle, shots go through one zombie |

Ammo for an upgraded (Forged) version of a wall weapon costs 4500.

### Mystery crate: 950

Gives a random weapon you don't already have. Press **X** to take it before it disappears (10 seconds). The crate starts in one of three spots (bunker, yard or lab), and after a few uses it may move: you get your points back and it reappears in another spot (look for its light beam).

| Weapon | Type |
|---|---|
| Kestrel SMG, Breacher 12g, R-14 Ranger, Viper AR | Same as the wall weapons |
| Havoc LMG | Machine gun with a 100-round belt |
| Longshot .50 | Scoped sniper rifle, pierces several zombies |
| Hammer Launcher | Explosive launcher |
| Arc Projector (rare) | Lightning that jumps between up to 6 zombies |

You can carry two weapons. Buying a third replaces the one in your hands.

### The Forge: 5000 (needs power)

In the lab. Drop in the weapon you're holding, wait a few seconds, then pick up its upgraded version within 12 seconds. Upgraded weapons do much more damage and carry more ammo:

P9 Hellfire (explosive rounds), R-14 Reaper, Kestrel Talon, Breacher Maw, Viper Venom, Havoc Overlord, Longshot Judge, Hammer of Ruin, Arc Tempest.

### Perks

Drink up to **4** perks. You lose all of them if you go down.

| Perk | Cost | Needs power | Effect |
|---|---|---|---|
| Iron Hide | 2500 | Yes | Health goes from 150 to 250 |
| Quick Hands | 3000 | Yes | Reload twice as fast |
| Second Wind | 1500 (500 solo) | No | Revive teammates twice as fast. Playing solo, you get back up by yourself (3 times per game) |
| Rapid Fire | 2000 | Yes | Fire about a third faster |
| Fleet Foot | 2000 | Yes | Move 15% faster |

There's no armor in the game. Iron Hide is the way to take more hits, and your health regenerates when you avoid damage for a few seconds.

### Power-ups

Killed zombies sometimes drop a glowing power-up (at most 4 per round). Walk into it to grab it for the whole team. It blinks and then disappears after about 25 seconds.

| Power-up | Effect |
|---|---|
| **Max Ammo** | Refills everyone's ammo |
| **Insta-Kill** (skull) | Every hit kills, for 30 seconds |
| **Double Points** (x2) | All points are doubled, for 30 seconds |
| **Nuke** | Kills every zombie on the map, +400 points each player |
| **Carpenter** (hammer) | Rebuilds every window, +200 points each player |

### Going down

When your health runs out you go down but can still shoot. A teammate has 30 seconds to hold **X** next to you to revive you. If nobody does, you bleed out and come back at the start of the next round with just a pistol. When everyone is down, it's game over.

## Online co-op (coming soon)

Online play between two Shields in different homes is in development. It is not in the game yet; this section will be updated with the full steps when it arrives as an automatic update.

How it will work:

- Both Shields use **Tailscale**, a free app that links the two devices over the internet without any router setup.
- One player picks **Host Online**, the other picks **Join Online** and selects the host. Each player plays on their own TV.

Optional, to get ready now:

1. On the Shield, open the **Google Play Store**, search for **Tailscale** and install it.
2. Open Tailscale and sign in. The host will send you an invite so both Shields end up on the same Tailscale network.

## Updates

- The game checks for updates every time it starts. Most updates download and apply automatically in a few seconds.
- Occasionally an update needs a new app version. The game downloads it and asks you to **press A to install**. The first time this happens, Android asks whether Nightfall may install apps: choose **Settings**, turn **Nightfall: Outpost** on, then go back and select **Install**.
- The build number is shown in the bottom-right corner of the title screen.

## Troubleshooting

- **"There was a problem parsing the package"**: the download is incomplete or the link was mistyped. In Downloader, delete the file and download again; it should be about 150 MB.
- **"App not installed"**:
  - Not enough free space: you need about 400 MB free.
  - An older copy signed differently is already installed: uninstall Nightfall: Outpost (Settings > Apps) and install again.
  - On builds before 8, the 2019 tube-shaped Shield TV couldn't install the game (`INSTALL_FAILED_NO_MATCHING_ABIS`). Download the latest version.
- **"Your TV is not allowed to install unknown apps"** or **Install does nothing**: turn on Downloader under Settings > Device Preferences > Security & restrictions > Unknown sources.
- **Blocked by Play Protect**: select **More details** > **Install anyway**.
- **Updates don't arrive**: the game only checks when it starts from scratch, and the Shield can keep it running in the background for a long time. Close it fully (Settings > Apps > Nightfall: Outpost > **Force stop**) or restart the Shield, then open it again while online. If the update check fails, the game simply starts with the version you have.

Direct download: [NightfallOutpost.apk](https://github.com/dennis-oleary/nightfall/releases/latest/download/NightfallOutpost.apk)
