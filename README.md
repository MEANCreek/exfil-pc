# Exfil PC

Sets up a Windows gaming PC to stream to the **Exfil** iPhone app, then shows whether it's ready.

## Download

**Easiest: [meancreek.github.io/exfil-pc](https://meancreek.github.io/exfil-pc/)** has the download and step-by-step help if your browser or Windows blocks it.

**[Download the Exfil PC installer (ExfilPC-Setup.exe)](https://github.com/MEANCreek/exfil-pc/releases/latest/download/ExfilPC-Setup.exe)**

1. Open **ExfilPC-Setup.exe** and choose **Yes** when Windows asks to allow changes.
2. If Windows says "Windows protected your PC": **More info > Run anyway** (the app isn't code-signed yet).
3. Click **Next**, then **Finish**. Exfil PC opens, and it's in the Start menu and on the desktop from then on.
4. Press **SET UP THIS PC**. If Windows asks to install a SudoMaker driver, choose Install. If a Tailscale sign-in page opens, sign in with the same account you'll use on your phone.
5. On your phone, open Exfil, tap your PC, and type the 4-digit PIN it shows into **Pair a phone**.

When it says **READY TO STREAM**, you're done. Exfil PC updates itself: when a new version is out, an **Update** button appears at the top. To remove it: Settings > Apps > Exfil PC > Uninstall (Apollo and Tailscale stay, so the PC can still stream).

Needs Windows 10 or 11 on a PC with an Intel or AMD processor. Prefer no installer? `ExfilPC.zip` on the [latest release](https://github.com/MEANCreek/exfil-pc/releases/latest) has the plain app.
