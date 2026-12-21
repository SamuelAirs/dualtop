---
title: Dualtop support
---

# Support

Dualtop turns your iPhone, and especially the foldable iPhone Duo, into a little laptop for your computers: your PC and Mac a tap away, and a workspace of its own for when you're not connected. Here's how to connect each, and what to try when something doesn't work.

Not got it yet? [Get Dualtop on the App Store](https://apps.apple.com/app/id6828438442) (free, for iPhone and iPad), and for a Windows PC, [Dualtop for Windows](pc).

## Connect to a computer

Dualtop opens on **Remote**, the list of your computers (if its workspace is showing instead, Remote is the first tool in the row along the bottom). Choose **Add a computer**.

The phone and the computer need to be on the same network, or joined by your own VPN.

### Any Windows PC (Home or Pro): Dualtop for Windows

Dualtop's own connection, with smooth video, and with Dualtop Plus the PC's sound and game controllers.

1. On the PC, open **[samuelairs.github.io/dualtop/pc](pc)**, download **Dualtop for Windows** and run it. It isn't code-signed yet, so Windows asks a few questions on the way in ("Windows protected your PC": **More info**, then **Run anyway**); that page describes each one.
2. When it's installed, a pairing page opens on the PC with a code. Later, to pair another phone: click Dualtop's icon by the PC's clock and choose **Pair a phone**.
3. On the phone, choose **Dualtop for Windows**, then **Pair with your PC**, and scan the code the PC shows.

### Windows Pro: Remote Desktop

1. On the PC: **Settings > System > Remote Desktop**, turned on.
2. In Remote, choose **Windows PC** and enter the PC's address (for example 192.168.1.20), user name and password.
   - With a Microsoft account, use its email address and its password, not the PIN.
   - If Windows only lets you sign in with Windows Hello, turn off "Only allow Windows Hello sign-in for Microsoft accounts" (Settings > Accounts > Sign-in options).

### A Mac: Screen Sharing

1. On the Mac: **System Settings > General > Sharing > Screen Sharing**, turned on.
2. In Remote, Macs sharing their screens nearby are listed under **Nearby**. Pick yours and sign in with the Mac's own user name and password.

### Linux: VNC

Turn on its VNC server with a VNC password, then choose **Mac or VNC** in Remote and enter its address. Leave the user name empty.

## Using it

- **Clicking:** tap the trackpad. Right-click: tap with two fingers, or tap its bottom-right corner.
- **Dragging:** tap, then touch again and slide. Or rest a thumb on the bottom of the trackpad and slide another finger.
- **The ••• menu:** Ctrl+Alt+Del, paste from the phone, switching between open computers, Dualtop's own workspace, and disconnecting.
- **A bigger screen** (Dualtop Plus): start Screen Mirroring to an Apple TV from Control Center, or plug in a monitor or TV by cable. The computer moves to the big screen at full size, and the phone becomes its keyboard and trackpad.
- **An Apple Pencil as a pen** (Dualtop Plus, with Dualtop for Windows): the Pencil draws on the PC as a pen, with pressure and tilt, in Windows programs that take one.

## Free, and Dualtop Plus

Dualtop is free for good with its workspace and one computer, by any of the ways above, with the full keyboard, the trackpad and every layout. Dualtop Plus is one payment, with no subscription: **Settings > Dualtop Plus** in the app. It adds more computers and computers in windows, moving files, the PC's sound and game controllers, the Apple Pencil as a pen, and the big screen.

## Moving files

Moving files is part of Dualtop Plus.

**With Dualtop for Windows:**

- **Phone to PC:** while connected, open the **•••** menu and choose **Send a file to the PC…**, then pick the file. The PC asks "Save it?" and puts it in Downloads, or in the folder chosen there.
- **PC to phone:** click Dualtop's icon by the PC's clock and choose **Send a file to the phone…**. It lands in **Files > Downloads** in Dualtop.

**Over Remote Desktop:**

1. In Dualtop's **Settings > Remote**, set "Files in Windows over Remote Desktop" to **Read only** or **Read and write**. It starts off.
2. Connect to the PC again.
3. In Windows, open File Explorer. Dualtop's Files folder is in **This PC** as **Dualtop on iPhone**, or at <code>&#92;&#92;tsclient&#92;Dualtop</code>.

**Copy and paste (text):** to paste what you copied on your phone into any computer, choose **Paste from this phone** in the **•••** menu. Text you copy on a computer comes back to your phone over Remote Desktop and VNC; Dualtop for Windows doesn't send the PC's clipboard to the phone yet.

## When something doesn't work

- **"Can't be reached":** the phone and computer must be on the same network, or connected through your VPN. Check that iOS allowed Dualtop on the local network: **Settings > Privacy & Security > Local Network**. A guest Wi-Fi that keeps its devices apart won't let the phone find the PC.
- **Windows won't run Dualtop for Windows:** it isn't code-signed yet. "Windows protected your PC" has **More info**, then **Run anyway**. If the message names **Smart App Control**, Windows gives no way past it for one program, and Dualtop for Windows can't be installed on that PC for now; Remote Desktop still works on Windows Pro. Each question Windows asks is on the [download page](pc).
- **The phone doesn't find the PC to pair:** look for Dualtop's icon by the PC's clock (maybe under the **^** arrow). If it isn't there, open **Dualtop** from the Start menu. Then choose **Pair a phone** from the icon and scan the code.
- **Remote Desktop refuses the sign-in:** check the user name and password as above. Remote Desktop needs Windows Pro or higher. On Windows Home, use Dualtop for Windows.
- **"The certificate isn't the one it had before":** Windows renews its Remote Desktop certificate every few months. If that's all it is, edit the computer in Remote and choose **Trust its new certificate**.
- **Anything else:** open Dualtop's **Settings > Diagnostics** and choose **Copy all**, then send it along with what you tried. It contains connection steps only: no passwords, keys or account names.

## Contact

Open an issue at [github.com/SamuelAirs/dualtop/issues](https://github.com/SamuelAirs/dualtop/issues). Issues are public, so never include a password or anything private. The Diagnostics are fine to paste: they hold connection steps only.

## Privacy

Dualtop collects nothing about you. See the [privacy policy](privacy).
