<p align="center">
  <img src="art/masthead.png" width="100%" alt="Linewire — Instant messaging for Windows">
</p>
<p align="center">
  <a href="https://github.com/mattialecce/linewire/releases/latest/download/Linewire.exe"><img src="art/download.png" width="252" alt="Download Linewire.exe for Windows"></a><br>
  <b>2.2.0</b> &nbsp; · &nbsp; Windows 10 &amp; 11 x64 &nbsp; · &nbsp; 8.5 MB &nbsp; · &nbsp; Portable or installed
</p>
<p align="center">
  <a href="#first-chat"><img src="art/chat-icon.png" width="23" align="absmiddle" alt=""> <b>First chat</b></a> &nbsp; &nbsp; <a href="#themes"><img src="art/themes-icon.png" width="23" align="absmiddle" alt=""> <b>Themes</b></a> &nbsp; &nbsp; <a href="#privacy"><img src="art/shield-icon.png" width="23" align="absmiddle" alt=""> <b>Privacy</b></a> &nbsp; &nbsp; <a href="#help"><img src="art/help-icon.png" width="23" align="absmiddle" alt=""> <b>Help</b></a>
</p>

<p align="center">
  <b>Find friends by name in World.</b> Start a group or open a private room with an invite.<br>
  Text only &nbsp; · &nbsp; No email required &nbsp; · &nbsp; <a href="https://github.com/mattialecce/linewire/releases/latest">What’s new in 2.2.0</a>
</p>
<p align="center">
  <a href="art/world-chat.png"><img src="art/world-chat.png" width="620" alt="A live group conversation in World"></a>
</p>

<p align="center">
  <a href="#windows">Tray &amp; shortcuts</a> &nbsp; · &nbsp; <a href="#announcements">Announcements</a> &nbsp; · &nbsp; <a href="#troubleshooting">Troubleshooting</a>
</p>

## First chat

<table>
<tr>
<td width="48%"><img src="art/world-home.png" alt="Linewire World home screen"></td>
<td>
<b>1 &nbsp; Open Linewire</b>
<p>Choose <b>Keep portable</b> or <b>Add to Start</b>. Everyone uses the same EXE.</p>
<b>2 &nbsp; Sign in to World</b>
<p>Choose a name. The first sign-in claims it. Everyone online can see your name. Press <b>Ctrl+K</b> to find a friend or <b>Ctrl+N</b> to start a group.</p>
<b>3 &nbsp; Check your friend’s identity</b>
<p>Compare the six <b>Safety code</b> words on a call. If all six match, choose <b>Match &amp; save</b>.</p>
</td>
</tr>
</table>

**Direct and group messages are end-to-end encrypted.** Both people must be online. **Global Chat is public.** World currently supports 64 people plus one operator.

**Upgrading from 1.5.9?** Choose **Private rooms** before signing in to find Host and Join. Private room names are separate from World reservations. A temporary room closes when the host quits. Anyone with a shared room invite can reopen it, so keep it private.

## Themes

Choose a theme in **Settings**. Each has its own send, receive, active-chat and announcement sounds. Click any screenshot for the full-size view.

<table>
<tr><th>Web2</th><th>Retro IM</th></tr>
<tr><td><a href="art/world-chat.png"><img src="art/world-chat.png" alt="Steel blue with rounded bubbles"></a></td><td><a href="art/retro.png"><img src="art/retro.png" alt="Classic gray with square bubbles"></a></td></tr>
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
<p>Right-click for Settings, Mute sounds or Exit. <b>Alt+F4</b> also quits. Quitting as host closes a temporary room.</p>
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
| Find a friend / start a group | Ctrl+K / Ctrl+N |
| Search this conversation | Ctrl+Shift+F |
| Invite a buddy in private rooms | Ctrl+I |
| Settings / Help | Ctrl+, / F1 |

Long messages fold after four lines in Global Chat and six in ordinary DMs. Select **… more** to read the rest.

Enable **Send new contacts to Requests** to keep new conversations quiet. Accepting a request allows replies for this session. Verifying and saving a buddy carries over to other rooms. Hosts can right-click a buddy to kick or ban their current identity for the room.

</details>

<details>
<summary><b>Updates and uninstalling</b></summary>

Windows may show an unknown publisher warning on first download. This build has no Windows publisher certificate. Use the [official release](https://github.com/mattialecce/linewire/releases/latest). Linewire checks the signature and file hash of updates before installing on exit. Click the version in **Settings → Help** for progress.

Exit Linewire first. Remove installed copies through **Windows Settings → Apps → Installed apps → Linewire**. For a portable copy, turn off startup before deleting the EXE.

**Delete my Linewire data** is optional. Back up your identity first. Exported backups and public GitHub posts remain separate.

</details>

## Privacy

<p align="center"><img src="art/relay-path.png" width="100%" alt="In an Internet room your PC encrypts a direct message. A relay forwards it and sees connections and timing. Your buddy decrypts it."></p>

World runs on Cloudflare. The service processes network addresses, traffic timing, sizes and destinations. Other World users can see your handle and public keys. The service does not send them your IP address. Linewire has not had an independent security audit.

| What | Where it goes |
| --- | --- |
| World chat | No server chat history. Sign out to clear messages and drafts. Recipients can keep copies. |
| World names | The service keeps handle and public key bindings, bans and the last active UTC day. Admin can release offline names. A replacement gets a different identity. |
| Identity and buddies | Windows protects local keys and saved contacts. A checkmark identifies an official profile. Only admin has World moderation tools. |
| Private rooms | Room hosts can see routing metadata. Relays see IPs and timing. Direct and LAN connections expose your IP to the host. Drafts and queued messages can persist on your PC. |

> [!IMPORTANT]
> **Back up your identity before erasing data.** Choose **Settings → Back up identity**. Choose a password or 12 recovery words. Keep the saved file and its password or words in separate safe places. Linewire reopens the file to check it. Your sign-in PIN alone cannot restore an identity.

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

For World, check that you’re both online and using the latest version. For temporary rooms, make sure the host hasn’t quit. Ask for a fresh invite. On both PCs, run <b>Settings → Test on this PC</b> from the welcome screen. The test checks this machine. A school or work network can still block Internet rooms.

</details>
<details>
<summary><b>I closed the window. Why is my room still running?</b></summary>

If Close to tray is on, right-click Linewire near the Windows clock and choose <b>End room and exit</b>. You can also press <b>Alt+F4</b> in the app.

</details>
<details>
<summary><b>My message is queued</b></summary>

This applies to private rooms. The message is waiting on your PC. Reconnect with the same buddy and room identity to send it, or use the small × to cancel. A queued message has not reached your buddy.

</details>

## Help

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
