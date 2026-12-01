# Exfil PC

Sets up a Windows gaming PC to stream to the **Exfil** iPhone app, then shows whether it's ready.

## Download

**[Download Exfil PC (ExfilPC.zip)](https://github.com/MEANCreek/exfil-pc/releases/latest/download/ExfilPC.zip)**

1. Unzip it, right-click **ExfilPC.exe** → **Run as administrator** → Yes.
2. If Windows says "Windows protected your PC": **More info → Run anyway** (the app isn't code-signed yet).
3. Press **SET UP THIS PC**. If Windows asks to install a SudoMaker driver, choose Install. If a Tailscale sign-in page opens, sign in with the same account you'll use on your phone.
4. On your phone, open Exfil, tap your PC, and type the 4-digit PIN it shows into **Pair a phone**.

When it says **READY TO STREAM**, you're done. Exfil PC updates itself: when a new version is out, an **Update** button appears at the top.

Windows on ARM: use `ExfilPC-arm64.exe` from the [latest release](https://github.com/MEANCreek/exfil-pc/releases/latest).
