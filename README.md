<p align="center">
  <img src="icon.png" width="112" alt="Exfil PC icon">
</p>

<h1 align="center">Exfil PC</h1>

<p align="center">
  <b>Play your PC games on your iPhone, iPhone Duo or iPad, at home or away.</b><br>
  Exfil PC gets your gaming PC ready for the Exfil app in one click.
</p>

<p align="center">
  <a href="https://github.com/MEANCreek/exfil-pc/releases/latest/download/ExfilPC-Setup.exe"><img src="https://img.shields.io/badge/Download_for_Windows-ExfilPC--Setup.exe-c8a24a?style=for-the-badge&logo=windows&logoColor=white" alt="Download for Windows"></a>
  <a href="https://testflight.apple.com/join/2P3PWhw3"><img src="https://img.shields.io/badge/iPhone_beta-TestFlight-c8a24a?style=for-the-badge&logo=apple&logoColor=white" alt="Get the iPhone beta on TestFlight"></a>
</p>

<p align="center">The iPhone app is open source: <a href="https://github.com/MEANCreek/exfil-ios">MEANCreek/exfil-ios</a></p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/MEANCreek/exfil-pc?label=version&color=555" alt="Latest version">
  <img src="https://img.shields.io/badge/Windows-10_%7C_11-555" alt="Windows 10 or 11">
  <img src="https://img.shields.io/badge/updates-automatic-555" alt="Updates itself">
</p>

<p align="center">
  <img src="media/exfil-demo.gif" width="800" alt="Exfil streaming Escape from Tarkov from a gaming PC at 60 fps">
  <br><sub>A real stream from a gaming PC over home Wi-Fi, recorded in Exfil: about 32 ms, 60 fps, no packet loss. <a href="https://meancreek.github.io/exfil-pc/media/exfil-montage.mp4">Watch in HD</a></sub>
</p>

---

## Get going in 3 steps

**1. Install it.** Open **ExfilPC-Setup.exe** and click **Yes**, then **Next** and **Finish**.

> Windows may say *"Windows protected your PC"*. Exfil is a passion project, free while it's in beta, and isn't code-signed yet (signing costs hundreds of dollars a year), so Windows shows this. Click **More info → Run anyway**. Your browser might warn you too: choose **Keep**. [Pictures of each warning →](https://meancreek.github.io/exfil-pc/#warnings)

**2. Press SET UP THIS PC.** Exfil PC installs and configures everything for you. Say yes to anything Windows asks (including a display driver), and sign in to Tailscale when your browser opens. Use the same account you'll use on your phone.

**3. Pair your phone.** Open Exfil, tap your PC, and type the 4-digit PIN it shows into **Pair a phone**.

When Exfil PC says **READY TO STREAM**, you're done. 🎮

### Rather set it up yourself?

Exfil PC is optional. The Exfil app works with any PC running [Apollo](https://github.com/ClassicOldSong/Apollo) or Sunshine, the same streaming software Moonlight uses. Skip anything you have already:

1. **Install Apollo** from its [releases page](https://github.com/ClassicOldSong/Apollo/releases/latest), and set a username and password when its settings page opens.
2. **Install [Tailscale](https://tailscale.com/download)** on the PC and sign in. Use the same account on your iPhone.
3. **Keep the PC awake:** Windows Settings → System → Power, sleep set to Never while plugged in.
4. **In Exfil**, tap **Add PC manually** and type the PC's Tailscale address (it starts with `100.`; click the Tailscale icon in the taskbar to see it).
5. **Pair:** type the 4-digit PIN Exfil shows into Apollo's settings page (`https://localhost:47990`) under **PIN**.

Sunshine works too, but only Apollo can resize the PC's screen to fit your iPhone exactly. Apollo gives full control only to the first device you pair; turn on permissions for others under **Clients** in its settings page.

## Built for iPhone Duo

Exfil was made on an iPhone Duo and follows it as you fold and turn it.

<p align="center">
  <a href="https://meancreek.github.io/exfil-pc/media/exfil-duo.mp4"><img src="media/exfil-duo-poster.jpg" width="640" alt="Escape from Tarkov on an unfolded iPhone Duo with Exfil's combat controls"></a>
  <br><sub>An offline raid on an unfolded iPhone Duo, with Exfil's Tarkov combat controls. <a href="https://meancreek.github.io/exfil-pc/media/exfil-duo.mp4">▶ Watch the video</a></sub>
</p>

- **Unfold it for the big picture.** Open flat in landscape, the stream fills the big inner screen in sharp 16:9, with Tarkov combat controls on top.
- **Hold it upright to use it like a laptop.** The game stays on top, and a trackpad, keys and your own buttons sit underneath. Pinch to zoom in on the map or your inventory.
- **Fold, unfold or rotate any time.** Exfil resizes the PC's screen to match and reconnects in a few seconds. There's nothing to set.

It works on any recent iPhone or iPad too.

## What it does for you

- **Installs the streaming host.** It sets up [Apollo](https://github.com/ClassicOldSong/Apollo), which streams your screen, with settings tuned for the lowest latency on your graphics card.
- **Makes it work away from home.** It sets up [Tailscale](https://tailscale.com), a free private network, so your phone can reach your PC from anywhere without opening router ports.
- **Fixes what gets in the way.** It checks firewall rules, sleep settings, your graphics driver and stretched or 4:3 pictures, each with a one-click fix.
- **Shows you what's happening.** It shows whether you're ready to stream, who's connected, and how the stream is doing.
- **Stays out of the way.** It lives in the system tray and keeps itself up to date.

## Questions

<details>
<summary><b>What does it install and connect to?</b></summary>

It installs Apollo and Tailscale, and changes only the Windows settings shown in its checklist. Exfil PC doesn't collect or send any data about you. It only connects to GitHub (for updates and Apollo) and Tailscale (to install it). Streams go directly between your PC and your phone. A phone can only connect after you type its PIN on the PC. Every release lists its SHA-256 checksums in `SHA256SUMS.txt`.
</details>

<details>
<summary><b>Could streaming get me banned?</b></summary>

Exfil is remote play, the same idea as Parsec or Steam Link: your PC runs the game, and your phone shows the picture and sends the presses you make.

- **You're always in control.** Every button sends the key or click you press, once. Sticks and the scroll slider move the mouse or scroll only while you hold them, faster the further you push, and stop the moment you let go. Exfil never presses anything on its own and never chains keys together.
- **No macros, rapid fire, recoil help or aim assist.** Not now, not ever.
- **It never touches the game.** Exfil and Exfil PC don't read or change any game's files or memory.

Anti-cheat decisions belong to each game's developer, so no streaming app can promise you won't be banned. If you're unsure about a game, check its rules or ask its support team.
</details>

<details>
<summary><b>What do I need?</b></summary>

- A Windows 10 or 11 PC with an Intel or AMD processor (ARM PCs aren't supported).
- The Exfil app on your iPhone or iPad.
- A free Tailscale account, if you want to play away from home.
</details>

<details>
<summary><b>How do I update it?</b></summary>

You don't have to do anything: when a new version is out, an **Update** button appears at the top of Exfil PC.
</details>

<details>
<summary><b>How do I remove it?</b></summary>

Go to **Settings → Apps → Exfil PC → Uninstall**. Apollo and Tailscale stay installed so your PC can still stream. Remove them the same way if you don't want them.
</details>

<details>
<summary><b>Something isn't working</b></summary>

Use the feedback option in TestFlight, or [open an issue](https://github.com/MEANCreek/exfil-pc/issues) with what you see on screen.
</details>

---

<p align="center">
  <a href="https://meancreek.github.io/exfil-pc/">Download page with step-by-step help</a> ·
  <a href="https://github.com/MEANCreek/exfil-pc/releases/latest">All downloads and checksums</a> ·
  <a href="https://meancreek.github.io/exfil-pc/terms.html">Terms of use</a><br>
  <sub>Exfil is a passion project, free while it's in beta. It isn't affiliated with Battlestate Games, Apollo or Tailscale.</sub>
</p>
