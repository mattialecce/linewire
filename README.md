<p align="center">
  <img src="art/masthead.png" width="100%" alt="Linewire — Instant messaging for Windows">
</p>
<p align="center">
  <a href="https://github.com/mattialecce/linewire/releases/latest/download/Linewire.exe"><img src="art/download.png" width="252" alt="Download Linewire.exe for Windows"></a><br>
  <b>1.5.6</b> &nbsp; · &nbsp; Windows 10 &amp; 11 x64 &nbsp; · &nbsp; 7.7 MB &nbsp; · &nbsp; Portable or installed
</p>
<p align="center">
  <a href="#first-chat"><img src="art/chat-icon.png" width="23" align="absmiddle" alt=""> <b>First chat</b></a> &nbsp; &nbsp; <a href="#themes"><img src="art/themes-icon.png" width="23" align="absmiddle" alt=""> <b>Themes</b></a> &nbsp; &nbsp; <a href="#privacy"><img src="art/shield-icon.png" width="23" align="absmiddle" alt=""> <b>Privacy</b></a> &nbsp; &nbsp; <a href="#help"><img src="art/help-icon.png" width="23" align="absmiddle" alt=""> <b>Help</b></a>
</p>

<p align="center">
  Start a room, send a friend your invite and pick their name to talk privately.<br>
  Text only &nbsp; · &nbsp; No sign-up &nbsp; · &nbsp; <a href="https://github.com/mattialecce/linewire/releases/latest">What’s new in 1.5.6</a>
</p>
<p align="center">
  <a href="art/chat.png"><img src="art/chat.png" width="620" alt="A verified private conversation between Jamie and Alex in the Web2 theme"></a>
</p>

## First chat

<table>
<tr>
<td width="48%"><img src="art/join.png" alt="Linewire Join and Host screen"></td>
<td>
<b>1 &nbsp; Open Linewire</b>
<p>Choose <b>Keep portable</b> or <b>Add to Start</b>. Everyone uses the same EXE.</p>
<b>2 &nbsp; Pick a side</b>
<p>One person chooses <b>Host</b> and shares the invite privately. Everyone else chooses <b>Join</b> and pastes it.</p>
<b>3 &nbsp; Check your buddy</b>
<p>Open <b>Safety code</b>. Compare the six words on a call. If all six match, choose <b>Match &amp; save</b>.</p>
</td>
</tr>
</table>

**Direct messages are end-to-end encrypted.** Everyone in the room can read **Global Chat**, including the host. Anyone with the invite can join until the host ends the room.

## Themes

Choose a look in Settings. Each theme has its own sounds for sending, receiving, active chats and announcements.

<table>
<tr><th>Web2</th><th>Retro IM</th></tr>
<tr><td><a href="art/chat.png"><img src="art/chat.png" alt="Steel blue with rounded bubbles"></a></td><td><a href="art/retro.png"><img src="art/retro.png" alt="Classic gray with square bubbles"></a></td></tr>
<tr><th>Sage</th><th>Plum</th></tr>
<tr><td><a href="art/sage.png"><img src="art/sage.png" alt="Sage green"></a></td><td><a href="art/plum.png"><img src="art/plum.png" alt="Plum purple"></a></td></tr>
</table>

## Windows

<table>
<tr>
<td width="48%"><img src="art/settings.png" alt="Settings with independent tray and startup checkboxes"></td>
<td>
<b>Close to tray</b>
<p>Click X to keep hosting in the background. The minus button always minimizes to the taskbar.</p>
<b>Start in tray with Windows</b>
<p>Open quietly at sign-in. You stay signed out. Both tray options start off.</p>
<b>Tray menu</b>
<p>Right-click for Settings, Mute sounds or Exit. <b>Alt+F4</b> also quits. Quitting as host disconnects everyone.</p>
</td>
</tr>
</table>

<details>
<summary><b>Shortcuts and message requests</b></summary>

| Action | Shortcut |
| --- | --- |
| Send a message / start another line | Enter / Shift+Enter |
| Recall sent text / return to draft | ↑ or ↓ / Esc |
| Switch conversations | Ctrl+Tab |
| Search incoming requests | Ctrl+F |
| Invite a buddy | Ctrl+I |
| Settings / Help | Ctrl+, / F1 |

Enable **Move new senders to Requests** to keep new conversations quiet. Accepting a request allows replies for this session. Verifying and saving a buddy carries over to other rooms. Hosts can right-click a buddy to kick or ban their current identity for the room.

</details>

<details>
<summary><b>Updates and uninstalling</b></summary>

Windows may show an unknown publisher warning on first download. This build has no Windows publisher certificate. Use the [official release](https://github.com/mattialecce/linewire/releases/latest). Linewire checks the signature and file hash of updates before installing on exit. Click the version in **Settings → Help** for progress.

Exit Linewire first. Remove installed copies through **Windows Settings → Apps → Installed apps → Linewire**. For a portable copy, turn off startup before deleting the EXE.

**Delete my Linewire data** is optional. Back up your identity first. Exported backups and public GitHub posts remain separate.

</details>

## Privacy

| What | Where it goes |
| --- | --- |
| Private messages | Delivered to the recipient. No server chat history. |
| Drafts and queued messages | Protected on your PC. Both people must reconnect to the same room profile for delivery. Click × to cancel a queued message. |
| Identity and buddies | Saved under your Windows account. Set a PIN and keep your backup file separate from its 12 recovery words. |
| Network addresses | Internet rooms use iroh relays. Relays see IPs and traffic timing. Direct and LAN connections can expose your IP to the host. |

> [!IMPORTANT]
> **Back up your identity before erasing data.** In a room, choose **Settings → Back up my identity**. Save the encrypted file and keep its recovery words separately. Your PIN or password alone cannot restore a deleted identity.

A name alone cannot identify your friend. If their safety words change, check with them again before sharing anything private.

## Help

**Update before contacting support.** Version 1.5.5 replaced the official admin and support keys. Older versions cannot verify the new admin or send tickets to the new inbox.

The verified **linewire** account keeps the last 100 signed posts with local timestamps. Look for its envelope at sign-in or in the buddy list. It only appears when there is a post. Linewire checks GitHub at launch and every five minutes. GitHub sees your IP and request timing. The app remembers the last post you opened on this Windows account.

Choose **View full** to see complete links. Linewire asks before opening a website. Long messages in Global Chat and ordinary private chats have a **… more** button.

<p align="center"><img src="art/announcements.png" width="620" alt="Example of three signed posts with local times and an update link"><br><sub>Example announcements in the web2 theme</sub></p>

Press **F1** for **Contact support**. Chat works without GitHub. Support requires GitHub sign-in.

<details>
<summary><b>Before opening a support ticket</b></summary>

Linewire encrypts your question locally. Your GitHub name, posting time, ticket ID and encrypted message are public and can be copied permanently. Leave the prefilled title and body unchanged. Never add personal information, PINs, invites or recovery words.

Submit the issue on GitHub. Return to **Contact support** on the same Windows account to check for a signed reply. GitHub may take a few minutes to index your issue.

</details>

<details>
<summary>Linewire profile pictures</summary>
<p align="center">
  <a href="art/buddy.png"><img src="art/buddy.png" width="128" alt="Blue Linewire buddy with green chat bubble"></a>
  <a href="art/buddy-clear.png"><img src="art/buddy-clear.png" width="128" alt="Linewire buddy with transparent background"></a>
</p>
<p align="center">
  <a href="art/sky.png"><img src="art/sky.png" width="96" alt="Sky blue avatar"></a>
  <a href="art/night.png"><img src="art/night.png" width="96" alt="Midnight avatar"></a>
  <a href="art/ice.png"><img src="art/ice.png" width="96" alt="Ice avatar"></a>
  <a href="art/clear.png"><img src="art/clear.png" width="96" alt="Transparent avatar"></a>
</p>
</details>
