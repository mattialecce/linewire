<p align="center">
  <img src="art/masthead.png" width="100%" alt="Linewire — Instant messaging for Windows">
</p>
<p align="center">
  <a href="https://github.com/mattialecce/linewire/releases/latest/download/Linewire.exe"><img src="art/download.png" width="252" alt="Download Linewire.exe for Windows"></a><br>
  <b>1.5.9</b> &nbsp; · &nbsp; Windows 10 &amp; 11 x64 &nbsp; · &nbsp; 7.7 MB &nbsp; · &nbsp; Portable or installed
</p>
<p align="center">
  <a href="#first-chat"><img src="art/chat-icon.png" width="23" align="absmiddle" alt=""> <b>First chat</b></a> &nbsp; &nbsp; <a href="#themes"><img src="art/themes-icon.png" width="23" align="absmiddle" alt=""> <b>Themes</b></a> &nbsp; &nbsp; <a href="#privacy"><img src="art/shield-icon.png" width="23" align="absmiddle" alt=""> <b>Privacy</b></a> &nbsp; &nbsp; <a href="#help"><img src="art/help-icon.png" width="23" align="absmiddle" alt=""> <b>Help</b></a>
</p>

<p align="center">
  <b>One Windows app for you and your friends.</b> Host a room or join with an invite.<br>
  Text only &nbsp; · &nbsp; No sign-up &nbsp; · &nbsp; <a href="https://github.com/mattialecce/linewire/releases/latest">What’s new in 1.5.9</a>
</p>
<p align="center">
  <a href="art/chat.png"><img src="art/chat.png" width="620" alt="A verified private conversation between Jamie and Alex in the Web2 theme"></a>
</p>

<p align="center">
  <a href="#windows">Tray &amp; shortcuts</a> &nbsp; · &nbsp; <a href="#announcements">Announcements</a> &nbsp; · &nbsp; <a href="#troubleshooting">Troubleshooting</a>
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

**Direct messages are end-to-end encrypted.** Everyone in the room can read **Global Chat**, including the host. Treat the invite like a key. The room closes for everyone when the host quits.

## Themes

Choose a theme in **Settings**. Each has its own send, receive, active-chat and announcement sounds. Click any screenshot for the full-size view.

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

Long messages fold after four lines in Global Chat and six in ordinary DMs. Select **… more** to read the rest.

Enable **Move new senders to Requests** to keep new conversations quiet. Accepting a request allows replies for this session. Verifying and saving a buddy carries over to other rooms. Hosts can right-click a buddy to kick or ban their current identity for the room.

</details>

<details>
<summary><b>Updates and uninstalling</b></summary>

Windows may show an unknown publisher warning on first download. This build has no Windows publisher certificate. Use the [official release](https://github.com/mattialecce/linewire/releases/latest). Linewire checks the signature and file hash of updates before installing on exit. Click the version in **Settings → Help** for progress.

Exit Linewire first. Remove installed copies through **Windows Settings → Apps → Installed apps → Linewire**. For a portable copy, turn off startup before deleting the EXE.

**Delete my Linewire data** is optional. Back up your identity first. Exported backups and public GitHub posts remain separate.

</details>

## Privacy

<p align="center"><img src="art/relay-path.png" width="100%" alt="In an Internet room your PC encrypts a direct message. A relay forwards it and sees connections and timing. Your buddy decrypts it."></p>

The host forwards private messages and can see who is talking to whom. Compare the six words with your friend before sharing anything sensitive. **Global Chat is public to the room** and uses a different path from encrypted DMs.

| What | Where it goes |
| --- | --- |
| Private messages | Delivered to the recipient. No server chat history. |
| Drafts and queued messages | Protected on your PC. Both people must reconnect to the same room profile for delivery. Click × to cancel a queued message. |
| Identity and buddies | Saved under your Windows account. Set a PIN and save your encrypted backup. Keep its password or 12 words separately. |
| Network addresses | Internet rooms use iroh relays. Relays see IPs and traffic timing. Direct and LAN connections can expose your IP to the host. |

> [!IMPORTANT]
> **Back up your identity before erasing data.** In a room, choose **Settings → Back up my identity**. Choose a password or 12 recovery words. Keep the saved file and its password or words in separate safe places. Linewire reopens the file to check it. Your sign-in PIN alone cannot restore an identity.

If the safety words change, call your friend before accepting a new identity. A matching name is never enough.

## Announcements

<table><tr>
<td width="58%"><a href="art/announcements.png"><img src="art/announcements.png" alt="Example history with three signed announcements"></a></td>
<td>
<b>From the official linewire account</b>
<p>When there’s news, look for the envelope at sign-in or the <b>linewire</b> conversation. Posts are signed and read-only. Times use your local clock. A bright <b>New</b> label flags unread announcements.</p>
<p>Select <b>View full</b> for the full web address. You decide whether to open it. Links in ordinary chats stay plain text.</p>
<sub>Illustrated with sample posts.</sub>
</td></tr></table>

<details>
<summary>How the feed works</summary>

Linewire checks GitHub at launch and about every 30 seconds for up to 100 signed posts. GitHub sees your IP and request timing. Each identity on your PC has its own read status. Opening a post on the welcome screen never clears another identity’s New badge. An existing announcement may be marked new once after upgrading. Offline clients and GitHub caching can delay delivery. The feed is public. It does not contain room messages.

</details>

## Troubleshooting

<details>
<summary><b>My friend can’t join</b></summary>

Make sure the host hasn’t quit. Ask for a fresh invite. On both PCs, run <b>Settings → Test on this PC</b> from the welcome screen. The test checks this machine. A school or work network can still block Internet rooms.

</details>
<details>
<summary><b>I closed the window. Why is my room still running?</b></summary>

If Close to tray is on, right-click Linewire near the Windows clock and choose <b>End room and exit</b>. You can also press <b>Alt+F4</b> in the app.

</details>
<details>
<summary><b>My message is queued</b></summary>

It is waiting on your PC. Reconnect with the same buddy and room identity to send it, or use the small × to cancel. A queued message has not reached your buddy.

</details>

## Help

**Update before contacting support.** Version 1.5.9 replaces the admin and support keys. Update before verifying admin, reading new announcements or opening a new ticket. If you had a question for the previous inbox, send it again from the current version.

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
