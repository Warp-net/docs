---
title: Getting Started
description: Install Warpnet, choose a network, create your account, connect your phone and learn what your login and password protect.
---

# Getting Started

This page takes you from download to your first post: installing the desktop app, choosing a network, creating an account, connecting the mobile app, and where your data lives. Operators of always-on servers should continue with [Running a node](running-a-node.md).

Warpnet has no central servers and no company holding accounts. The app you install *is* your node: it keeps your profile, posts, follows and chats on your computer and talks directly to other nodes. Nothing is registered anywhere.

## Install

### Desktop

Download the app from **[warpnet.site/download](https://warpnet.site/download)**. The buttons there fetch the files of the [latest GitHub release](https://github.com/Warp-net/warpnet/releases/latest). Every release, with all its files, is also mirrored to [Codeberg](https://codeberg.org/Warpnet/warpnet/releases), under the same tag.

| System | File | What you run |
|---|---|---|
| Windows x64 | `warpnet_windows_amd64.zip` | `warpnet.exe` |
| Linux x86-64 | `warpnet_linux_amd64.tar.gz` | `warpnet` |
| Linux ARM64 | `warpnet_linux_arm64.tar.gz` | `warpnet` |
| macOS (Intel and Apple silicon) | `warpnet_darwin.tar.gz` | `warpnet.app` |
| Linux (Snap) | `sudo snap install warpnet --beta` | `warpnet` |

Unpack the archive and run the file inside it. The Linux archive needs GTK 3 and WebKitGTK 4.1 installed (on Debian and Ubuntu the package is `libwebkit2gtk-4.1-0`).

> **Warning:** The macOS build is not signed, so macOS blocks the first launch. Try to open `warpnet.app` once, then open **System Settings → Privacy & Security**, scroll down, click **Open Anyway** and confirm.
{: .warning }

### Updates

| Installed from | How it updates |
|---|---|
| Windows or Linux archive | The app checks the latest release on Codeberg and on GitHub a minute after start and then every hour. When a newer version is out, it asks you: **Update now** replaces the app and restarts it, so you sign in again; **Later** skips that version until the app restarts. If the app cannot replace its own file (it sits in a folder only the system can write to), it only tells you about the new version and offers **Download**. |
| Snap | Snap updates the app; the in-app updater is off. |
| macOS | The app checks for releases the same way, but never replaces itself: when a newer version is out, it tells you and offers **Download**. Install the new version the same way as the first one. |

Start the app with `--node.self-update=false` to turn the check off.

### Verify the download

Every archive on the [GitHub release page](https://github.com/Warp-net/warpnet/releases/latest) and its [Codeberg](https://codeberg.org/Warpnet/warpnet/releases) mirror has a `<name>_checksums.txt` file with its SHA-256 hash and a `<name>_checksums.txt.sig` file with an Ed25519 signature of that file. Checking the hash:

```bash
sha256sum -c warpnet_linux_amd64_checksums.txt        # Linux
shasum -a 256 -c warpnet_darwin_checksums.txt          # macOS
```

On Windows, run `Get-FileHash warpnet_windows_amd64.zip` in PowerShell and compare the hash with the one in `warpnet_windows_amd64_checksums.txt`.

Checking the signature needs OpenSSL 3 or later. Save the project's release key as `release.pub`:

```text
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEA+PJtnzN+C//o1UVdUWlQkhMPrT0QTZfB+s87rLQgvUk=
-----END PUBLIC KEY-----
```

```bash
base64 -d warpnet_linux_amd64_checksums.txt.sig > listing.sig
openssl pkeyutl -verify -pubin -inkey release.pub -rawin \
  -in warpnet_linux_amd64_checksums.txt -sigfile listing.sig
```

The built-in updater checks every release against the same key before installing it ([`core/selfupdate/selfupdate.go`](https://github.com/Warp-net/warpnet/blob/main/core/selfupdate/selfupdate.go)).

### Phone

The phone apps have no accounts of their own: they pair with a running desktop app or [remote node](running-a-node.md#remote-node).

| Platform | Where |
|---|---|
| Android 7.0 or newer (64-bit ARM) | [F-Droid](https://f-droid.org/packages/site.warpnet.warpdroid/), or **Android (apk)** on [warpnet.site/download](https://warpnet.site/download) |
| iOS 17 or newer | [App Store](https://apps.apple.com/app/warpnet/id6835178022) |

Install the app now if you like, but connect it after you have created your account: see [Connect your phone](#connect-your-phone).

## Choose a network

Warpnet runs two networks that never mix:

| Network | Name | Use |
|---|---|---|
| Main | `warpnet` (alias `mainnet`) | The live network. The default. |
| Test | `testnet` | Trying things out. |

While the selected network has no account on this computer, the welcome screen shows a **Network** selector under **Sign up** (**Warpnet (main)** or **Testnet**). Picking one restarts the app on that network. From the command line:

```bash
warpnet --node.network testnet   # test network
warpnet --node.network mainnet   # main network
```

Things to know:

- Each network has its own data folder and its own account. The same login and password on another network give a different identity.
- Nodes talk only to nodes with the same network name and the same major version.
- The app starts on the main network unless told otherwise. To open an existing testnet account, start the app with `--node.network testnet` (or the environment variable `NODE_NETWORK=testnet`), or pick **Testnet** again on the welcome screen.
- The wallet is shown on testnet only.

## Sign up

Click **Sign up** on the welcome screen. The wizard has four steps and a progress bar. To bring back an account from a lost device, click **Restore account** instead: see [Restore without a backup](backup-and-restore.md#restore-without-a-backup).

**Step 1 of 4: Login.** Type the login you will sign in with. It is used exactly as typed (letter case and spaces count), and there is no second field to confirm it. You can change it later, together with the password. The login is not your name: it is never published, and your profile is shown to others as `Anonymous` until you set a name under **Edit profile → Name**.

**Step 2 of 4: Important information.** Tick all four statements to continue:

| Statement | In short |
|---|---|
| User Responsibility | You are responsible for what you upload. Objectionable content and abusive users are not tolerated and can be reported, hidden and blocked. |
| Content Distribution | What you publish is distributed to other nodes, which store it and show it. Messages go to the recipients' nodes. Copies other nodes already received may remain after you delete the original. |
| Local Storage Disclaimer | Your data is stored only on your device. If you lose access to it, the account comes back only as far as other nodes keep it. |
| Future Advertising | Warpnet may introduce sponsored content or advertisements. |

**Step 3 of 4: Password.** Type the password twice. A checklist turns green as each rule is met, and **Next** stays disabled until all rules pass and both fields match. The password must have:

- 8 to 32 characters
- one uppercase letter (A–Z)
- one lowercase letter (a–z)
- one digit (0–9)
- one special character: anything other than A–Z, a–z and 0–9 (`_` counts)

Leading and trailing spaces are removed before the password is used. The node counts the length in bytes, so letters outside the Latin alphabet count as two or more characters.

**Step 4 of 4: Create your account.** Under **Account recovery**, choose one:

- **With a recovery phrase** (the default). You get 24 words. If you forget your login or password, they let you set new ones, on this device or on a new one.
- **Login and password only.** Most private: only your login and password open the account. If you forget them, the account is lost. You can turn recovery on later in **Settings → Recovery phrase**.

The dialog links the Terms and the Privacy Policy (also in these docs: [Terms and Conditions](../legal/T&C.md), [Privacy Policy](../legal/PRIVACY-POLICY.md)). Click **Sign up**. The node creates your encrypted database, starts and joins the network.

With a recovery phrase, the app then shows **Your recovery phrase**. Write the words down on paper, in this order, type back the words it asks for and click **I wrote them down**. Anyone who has the words can open your account, so keep them offline.

A short tour then points out the main parts of the app. Replay it with **Take the tour** in the account menu.

## Sign in

On later launches the welcome screen shows a **Login** and **Password** form. Enter both exactly as at sign-up and click **Log in**. If either is wrong, the database does not open and the app shows an error.

Below the form:

- **Forgot password?** sets a new login and password with your recovery phrase.
- **Change login and password** sets new ones while you know the current ones.

Both give your node a new node ID and a new recovery phrase. See [Backup and restore](backup-and-restore.md#forgot-the-login-or-password).

**Sign out** in the account menu stops your node. To hide the window but keep the node running, set a PIN in **Settings → Screen lock** and use **Lock screen** in the account menu.

## Your login and password are your identity

Your login and password together are the secret behind your account. Two keys come from them:

| Comes from | Key | Used for |
|---|---|---|
| login + password | database key | Encrypts the local database: profile, posts, follows, chats, settings and the node key. The recovery phrase is this key written as 24 words. |
| database key + network | node key | Your node ID and the signature on everything your node sends. It is kept in the encrypted database. An older account keeps a key derived from login + password + network until it changes them. |

The database key is never stored on disk; it exists only while you are signed in. Consequences:

- **Only the recovery phrase resets the login and password.** With the 24 words you set new ones, on this device or on a new one. Without them there is no reset: nobody holds a copy of your login, password or keys.
- **Both can be changed.** The database moves to the key of the new pair, and your node gets a new node ID. Your node signs the change with the old key and the new one, so other nodes follow it. The old recovery phrase stops working.
- **Without the data folder, the account comes back only as far as other nodes keep it.** On a new device, **Restore account** finds the account on other nodes and brings back your profile, the tweets your followers kept, and your followers and followings whose nodes are online. Messages are not restored. See [Restore without a backup](backup-and-restore.md#restore-without-a-backup).
- **Your public name is separate.** Others see your profile name and user ID, never your login.

## Connect your phone

The Android and iOS apps work through your node, so your account, keys and data stay on your computer.

1. On the computer, sign in, open the account menu and choose **Sign in by QR-code**. A QR code appears.
2. Open the app on the phone. Until it is paired, it opens the QR scanner.
3. Scan the code. The app shows the node it found and asks you to confirm. On iOS, also turn on **I agree** for the content rules.
4. Tap **Connect**. The phone dials your node and pairs.

No camera at hand? Click **Copy connection data** under the QR code, send it to the phone over a channel you trust, choose **Enter pairing data manually** in the app and paste it. Anyone holding that data can pair a device with your node.

The phone and the computer do not have to be on the same Wi-Fi. The app tries your node's local address first, then its public address, and then goes through one of your node's bootstrap nodes; the traffic stays end-to-end encrypted between the phone and your node. A monitor icon in the app's top bar is green while your node is reachable and red while it is not.

Keep in mind:

- **Your node must be running and signed in** for the phone to work. If the computer sleeps or the app is closed, the phone shows red and keeps retrying.
- **Scan again after every sign-in.** Each time you sign in, your node starts and unpairs all phones. After the app restarts, the QR code is new: scan it. After signing out and back in without closing the app, the old code stays the same but no longer pairs: close and reopen the app, sign in and scan the new code.
- **Manage devices in Settings → Devices.** Up to 10 phones can be paired; **Remove** revokes one at once. The QR code never contains your login, password or private keys.

What the QR code contains, how the phone connects and what each app can do: [Mobile apps](mobile.md).

## What you can do

A Twitter-style network with nothing in the middle. Everything below is served by your own node.

| Area | Features |
|---|---|
| Posting | Tweets up to 2048 bytes, replies, retweets, quotes, edits, deletion, pinned tweets, polls (up to 4 options), images and video, emoji. In the desktop app, a reply, retweet or quote to someone else shows a spinner until their node has it, then a check; a red mark if it could not be delivered within 30 days |
| Reading | Home timeline, threads (opening a reply shows the thread above it), view counts, emoji reactions, who reacted and who retweeted |
| People | Profiles with a Replies tab that lists all of the person's replies, follow and unfollow, user search (name, user ID or Fediverse handle), **Who to follow** with online status. Confirmed Boosty, Fansly and Telegram accounts appear as badges next to the name; see [Linked accounts](#linked-accounts) |
| Messages | Direct chats with text, images and video, delivered node to node; queued for up to 30 days while the other node is offline. In the desktop app your messages show a spinner until the other node has them, then a check, or a red mark if they could not be delivered within 30 days. The other person sees a chat only once you send the first message |
| Notifications | In-app notifications; optional e-mail through your own SMTP account (**Settings → Email notifications**) |
| Your controls | Bookmarks, blocks, mutes, keyword filters. Images and videos from people outside your [trust circle](../trust-circle.md) wait for a tap; **Show media from unfamiliar authors** in **Settings → Preferences** loads them right away |
| Bring your history | **Import tweets from X** (Home screen or **Settings**): original tweets with up to four photos each from your X archive; replies, retweets, GIFs and videos are skipped |
| Other networks | Mastodon, Threads and Nostr accounts through a bridge gateway; see [Bridges](../bridge.md) |
| Your data | **Settings → Where is my data?** shows the folder your node keeps everything in; in the desktop app it also exports the data to an archive, imports one and deletes the data. See [Backup and restore](backup-and-restore.md) |
| Node | **Settings → Node rating**, **Devices**, **Network**, **Rate limiting**, **Bridge gateway**, **Meshtastic** (experimental: [reach peers behind NAT over a LoRa radio mesh](meshtastic.md)) |
| Experimental | Sponsored tweets that readers unlock by paying in USDT on TRON, and a TRON wallet (wallet on testnet only) |

### Linked accounts

In the desktop app and the browser dashboard you can show that a Boosty or Fansly account or a public Telegram channel is yours. In **Edit profile**, under **Linked accounts**, add the platform and your username there (for Telegram, the channel's name from its `t.me` link). The editor shows a code of eight emoji made from your node, the platform and the username. Put the code anywhere in that account's name or bio, or in the channel's name or description, and press **Check**. Each viewer's own node reads the account (Boosty and Fansly through their public API, Telegram from the channel's public page) and looks for the code, so nobody can claim an account they do not control. Confirmed accounts appear as badges next to your name; unconfirmed ones are not shown. The code does not mention Warpnet. It is tied to your node, so the same account needs a different code on testnet.

Only channels can be linked on Telegram: personal accounts, bots and groups have no public page to read.

Viewing a profile with a linked account makes your node contact Boosty, Fansly or Telegram, which see your IP address.

### Photos and videos

> **Warning:** For posts and messages with photos or videos, privacy and anonymity are **NOT guaranteed**. Upload photos and videos at your own risk. If you do not want to lose your privacy and anonymity, do not upload photos or videos. Posts and messages without photos or videos carry no such record.

Every photo and video you upload carries a sealed record of who uploaded it: your account and node, your computer, the camera and the original file. Warpnet adds it to fight illegal content. It is a protection first of all against child sexual abuse material (CSAM, child pornography) and violent content. Other users cannot open it, but anyone with enough computing power, such as the police, can. If a photo or video has a location, the country where it was taken is shown in its corner for everyone; the exact place is removed. The app asks you to confirm this before the first photo or video. Details: [Security](../security.md#media-metadata).

## Report content

On a tweet or a profile, choose **Report**, tick one or more reasons (spam or scam, harassment or bullying, hate speech, violence or threats, sexual content, child safety, self-harm or suicide, privacy violation, dangerous or weapons), optionally add a comment and submit. Keep the comment short: the node rejects a report longer than 256 characters, the selected reasons included.

- Reports go to moderator nodes, not to the reported user.
- Your report carries your user ID so the outcome can reach you as a notification.
- Only tweets and profiles can be reported. Direct messages cannot.

Blocks, mutes and keyword filters act on your own feed at once and need nobody's agreement. How verdicts are reached: [Moderation](../moderation.md).

## Where your data lives

| System | Folder |
|---|---|
| Linux, macOS | `~/.warpdata/<network>/storage/` |
| Linux (Snap) | `~/snap/warpnet/current/.warpdata/<network>/storage/` |
| Windows | `%LOCALAPPDATA%\warpdata\<network>\storage\` |

`<network>` is `warpnet` or `testnet`. The database inside is encrypted with your database key. Do not delete or move files while the app is running. To keep a copy or move to another computer, follow [Backup and restore](backup-and-restore.md).

When it starts, your node dials the bootstrap nodes in its list: by default, relay nodes run by the project. They help your node find other nodes, and if your node is behind NAT, other nodes and your phone reach it through them; relayed traffic stays end-to-end encrypted. You can use your own list in **Settings → Network** (applied when the node restarts). See [Network and transport](../network.md).

## Get help

- Telegram: [t.me/warpnetdev](https://t.me/warpnetdev)
- Bug reports: [github.com/Warp-net/warpnet/issues](https://github.com/Warp-net/warpnet/issues)
- E-mail: contact@warpnet.site

Warpnet is pre-1.0 and changes quickly. Use testnet to explore and report what breaks.

## See also

- [Mobile apps](mobile.md)
- [Running a node](running-a-node.md)
- [Backup and restore](backup-and-restore.md)
- [FAQ](../faq.md)
- [Security](../security.md)
