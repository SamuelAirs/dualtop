---
title: Dualtop for Windows
---
{% comment %}
For whoever publishes a new Dualtop for Windows: the version, the download link, the size and the
SHA-256 below name one release (now 0.10.4). Change all four together, in the same site publish
as the GitHub release. From 0.11.0 the program also answers on Tailscale's adapter when Tailscale
is on the PC: add that to the firewall line under "What it puts on your PC" then. The page as
prepared for 0.12.0 (all four, and that line) is in commit bb98e87: `git show bb98e87:site/pc.md`.
Step 3: the App Store's 1.0.0 (build 137, commit fd58862) opens on Remote, filling the screen, with
the workspace's row of tools put away until Remote's "Workspace" is tapped (`startWithComputers`
in ios/DuoDesk/Desk/DeskShell.swift); 1.1 opens the same way. The Dualtop app (from 1.1) shows
this page's address, so the page must stay at /pc.
{% endcomment %}

# Dualtop for Windows

The free program for your PC that the [Dualtop app](https://apps.apple.com/app/id6828438442) connects to. It works on Windows Home as well as Pro and brings smooth video. With Dualtop Plus in the app, it also carries the PC's sound and your game controllers.

**[Download Dualtop for Windows 0.10.4](https://github.com/SamuelAirs/dualtop-windows/releases/download/v0.10.4/Dualtop-for-Windows-0.10.4.exe)** · one file, 17 MB, for 64-bit Windows. It has been tried on Windows 11 only so far.

## Three steps

1. **Download it on the PC** with the link above, and open the file.
2. **Let Windows run it.** Windows asks a few questions first; each one is described below, so nothing is a surprise.
3. **Pair your phone.** A page opens on the PC with a code. Dualtop on the phone opens on **Remote**, the list of your computers: choose **Add a computer**, then **Dualtop for Windows**, then **Pair with your PC**, and scan the code. (If its workspace is showing instead, Remote is the first tool in the row along the bottom.)

The phone and the PC need to be on the same network (your home Wi-Fi, say), or joined by your own VPN. Dualtop has no servers in between.

## What Windows will ask

Dualtop for Windows isn't code-signed yet, so Windows doesn't know who made it and says so. This is what you'll see, in order:

1. **Your browser may hold the download back** and say the file "isn't commonly downloaded". Choose to keep it. In Microsoft Edge that's the **…** menu beside the download, then **Keep**, then **Show more** and **Keep anyway**.
2. **"Windows protected your PC"**, a blue box, when you open the file. Choose **More info**, then **Run anyway**. The box names the publisher as unknown: that's the missing signature.
3. **"Install Dualtop on this PC?"** This one is Dualtop's own question, and it says what it's about to do. Choose **OK**.
4. **"Do you want to allow this app from an unknown publisher to make changes to your device?"** Choose **Yes**. Dualtop needs this once, to install the Windows service that lets your phone use the PC at the sign-in screen as well as after it.
5. **"Dualtop is installed and running."** Its icon is by the clock (it may be under the **^** arrow), and the pairing page opens in your browser.

If Windows says **Smart App Control** blocked the file, there's no "Run anyway" for that: Dualtop for Windows can't be installed on that PC for now. A Windows Pro PC can still be reached by Remote Desktop, with nothing to install: see [Support](support).

To check your download, compare its SHA-256 with this one (in PowerShell: `Get-FileHash .\Dualtop-for-Windows-0.10.4.exe`):

`8eab2263cbdcd4599e11ea9bd7d6aec8d7db7ba2cdf3ce7eb41e14bfc788059c`

## What it puts on your PC

- The program, in `C:\Program Files\Dualtop`, with a Windows service named Dualtop and an icon by the clock.
- One firewall rule, for that program only, that answers your own local network and nothing beyond it.
- A Windows setting that lets a service send Ctrl+Alt+Del, so the phone can reach the sign-in screen.
- The keys of the phones you pair, and its logs, in `C:\ProgramData\Dualtop`. The keys are readable by the PC's administrators only.
- On a PC that doesn't have it already, ViGEmBus, the free driver by Nefarius that lets game controllers on your phone play on the PC. The installer's first question says so when it will.

To remove it: **Settings > Apps > Installed apps > Dualtop > Uninstall**. Everything above goes, and the Windows setting is put back as it was. The controller driver stays, since other programs may use it; it has its own entry there, "ViGEm Bus Driver".

Updating is the same as installing: run the newer file, and your paired phones stay paired.

## Free, and Dualtop Plus

Connecting to one computer is free for good, with the full keyboard, the trackpad and every layout. Dualtop Plus, one payment in the app, adds the PC's sound, game controllers, moving files, the Apple Pencil as a pen, more computers and the big screen.

[Dualtop](./) · [Support](support) · [Privacy](privacy)
