---
title: Backup and Restore
description: What to back up, how to export, import or move your Warpnet account, how to reset or change the login and password, how to bring the account back from other nodes, how to delete it, and what cannot be recovered.
---

# Backup and Restore

Warpnet keeps your account only on your own node. There is no server copy. Without a backup, other nodes can give back part of the account, but not all of it. This page explains what to back up, how to restore it or move it to another computer or a server, what to do if you forget the password, and what is lost for good.

## What makes up your account

Two things, and you need both:

| Piece | Where it is | What it gives you |
|---|---|---|
| Login and password | In your head or your password manager | The key that opens the database. The recovery phrase is the same key written as 24 words, and it lets you set a new login and password. |
| Database folder | On the node's disk | Everything else: your user ID, profile, posts, follows and followers, chats, bookmarks, notifications, paired devices, settings, and your node's private key. |

The database key is never written to disk, so the folder is useless without the login and password or the recovery phrase. Without the folder, they bring back only what other nodes keep: see [Restore without a backup](#restore-without-a-backup). More in [Your login and password are your identity](index.md#your-login-and-password-are-your-identity).

## What to back up

| Item | Path | Needed? |
|---|---|---|
| Database folder | `<base>/<network>/storage/` | Yes |
| Browser channel key | `<base>/<network>/ws-noise.key` | Remote node only |
| Your login and password | Your password manager | Yes, kept separately |
| Recovery phrase | On paper, offline | Recommended, kept separately |
| X archive `.zip` | Wherever you downloaded it | Optional, if you imported tweets |

`<base>` depends on the system:

| System | `<base>` |
|---|---|
| Linux, macOS | `~/.warpdata` |
| Linux, Snap | `~/snap/warpnet/current/.warpdata` |
| Windows | `%LOCALAPPDATA%\warpdata` |
| Docker (remote node image) | `/root/.warpdata` inside the container (your volume) |

`<network>` is `warpnet` for the main network and `testnet` for the test network. Each network is a separate account and needs its own backup. If the node runs with `--database.dir <name>`, the folder is `<base>/<network>/<name>/` instead of `storage`.

You do not have to work the path out: **Settings → Where is my data?** shows the folder the running node uses. In the browser dashboard of a remote node it shows the folder on the server, prefixed with the host you opened the dashboard from.

Not in the folder, so set them again after a move: the desktop screen-lock PIN, the light or dark theme, and **Show media from unfamiliar authors**. The app's window keeps these on the computer it runs on.

## Make a backup

### From the desktop app

1. Sign in and open **Settings → Where is my data?**.
2. Click **Export archive** and choose where to save it. The default name is `warpnet-data-<date>.zip`.

The node keeps running. The archive is a consistent snapshot of the database taken at that moment, not a copy of the live files, so it cannot be torn by a write in progress. Like the folder, it is encrypted with the key of your login and password and opens only in a Warpnet node ([`database/local-store/db.go`](https://github.com/Warp-net/warpnet/blob/main/database/local-store/db.go)). It holds the database only: for a remote node, keep `ws-noise.key` as well.

The browser dashboard of a remote node has no export: copy the folder on the server as below.

### By copying the folder

1. **Stop the node.** In the desktop app, open the account menu and choose **Sign out**: this stops the node and closes the database. Or quit the app. For a remote node, stop the process or container. A copy taken while the node runs can be incomplete.
2. **Copy the whole folder** somewhere safe.
3. **Start the node again** and sign in.

Linux and macOS:

```bash
tar -czf warpnet-backup-$(date +%F).tar.gz -C ~/.warpdata warpnet/storage
```

Snap: use `-C ~/snap/warpnet/current/.warpdata` instead. For testnet replace `warpnet/storage` with `testnet/storage`.

Windows (PowerShell):

```powershell
Compress-Archive -Path "$env:LOCALAPPDATA\warpdata\warpnet\storage" -DestinationPath warpnet-backup.zip
```

Docker volume of a remote node (stop the container first; replace `warpnet-data` with your volume's name from `docker volume ls`):

```bash
docker run --rm -v warpnet-data:/data -v "$PWD":/backup ubuntu:24.04 \
  tar -czf /backup/warpnet-data.tar.gz -C /data .
```

> **Warning:** The backup is encrypted with a key derived from your login and password, and nothing else protects it. Anyone who gets a copy can try passwords offline as long as they like. The recovery phrase is that key written as words, so whoever has the phrase opens the copy at once. Store the backup and the phrase like you store the password itself.
{: .warning }

A backup opens with the login and password that were current when it was made. After you change them, make a new backup.

## Restore or move to another machine

The same steps restore a backup and move an account to a new computer.

### Import an archive in the desktop app

1. Open **Settings → Where is my data?** and click **Import archive**, confirm that Warpnet will restart, and choose an archive made with **Export archive**.
2. The app stops the node, replaces the data folder with the archive and restarts.
3. Sign in with the login and password of the **imported** account, on the same network it was exported from.
4. Pair your phones again.

The data that was in the folder before is not deleted: it is kept next to it as `storage.<YYYYMMDD-HHMMSS>`. Settings opens only after signing in, so on a fresh installation either sign up with a throwaway account first and import over it, or copy the folder by hand as below. Import is not available in the browser dashboard of a remote node.

### Copy the folder by hand

1. **Install Warpnet** on the target machine. Do not sign up: launching the app without signing up creates no database.
2. **Stop the old node** if it still runs, and do not run both later. Both copies would present the same node ID to the network.
3. **With the app closed, put the folder back** at `<base>/<network>/storage/` on the target. If you already signed up there by mistake, move that `storage` folder aside first.
4. **Start the app on the same network** (`--node.network testnet` for testnet) and sign in with the same login and password. Because the folder holds an account, the app shows the sign-in form instead of **Sign up**.
5. **Pair your phones again.** A restarted node has a new pairing token, so open **Sign in by QR-code** and scan.

Your node ID, user ID, profile, follows, posts, chats and settings are back. Followers keep following you, because nothing about your identity changed.

### Moving between the desktop app and a remote node

The desktop app and the remote node use the same database format and layout, so an account can move between them in either direction:

- desktop to server: copy `<base>/<network>/storage/` into the container volume at `/root/.warpdata/<network>/storage/`, start the remote node and sign in from the browser;
- server to desktop: copy it back the other way.

A remote node also has `ws-noise.key`. Keep it when you move or restore a server, or every browser that used the node refuses to connect because the node's key changed. If it is lost, clear the site data for the dashboard in each browser and connect again.

### Moving between networks

Not possible. The identity key depends on the network name, so a main-network account and a testnet account are different identities even with the same login and password.

## Recovery phrase

The recovery phrase is 24 words that open the account without the password. If you forget the login or password, the words let you set new ones, on this device or on a new one. Anyone who has them can do the same.

- At sign-up, **With a recovery phrase** shows the words at the end. **Login and password only** skips them.
- At any time, open **Settings → Recovery phrase**, type your login and password, and click **Show the recovery phrase**.

Write the words down on paper, in this order, and keep them offline. The app then asks for a few of the words back: type them and click **I wrote them down**.

A phrase you wrote down stops working once you change your login or password. If someone may have seen your phrase, change the login and password, then write down the new phrase.

## Forgot the login or password

On the login screen, click **Forgot password?**. Type the **Recovery phrase**, a **New login** and a **New password**, and click **Set new login and password**.

- The account opens with the new login and password.
- The app shows a new recovery phrase: your old one no longer works. Write the new one down.
- Your node gets a new node ID, as after a change below.

Without the phrase there is no reset. Nobody holds a copy of your login, password or keys.

## Change the login and password

On the login screen, click **Change login and password**. Type the **Login** and the **Current password**, then the **New login** and the **New password**, and click **Change login and password**.

From inside the app, open **Settings → Recovery phrase**, click **Change login and password** and confirm with **Sign out**. The login and password can only change while the account is closed, so the app signs you out and opens the same form.

- The new login and password must differ from the old ones.
- The database moves to the key of the new pair. The old pair and the old recovery phrase stop working. See the new phrase in **Settings → Recovery phrase**.
- Your node gets a new node ID. Your node signs the change with its old key and its new one, and other nodes move your account to the new node ID when they hear of it. Your user ID, posts and followers stay. Nodes that have not updated yet will not recognize the new node ID until they do.
- Paired phones have to pair again.
- The wallet stays the same.

## Restore without a backup

If the device is lost and there is no backup, other nodes can give part of the account back. Restore only if the old device is lost. If it still works, log in there: two nodes with one node ID confuse the network.

1. Install Warpnet on the new device and start it on the network the account lives on (see [Choose a network](index.md#choose-a-network)). Do not sign up.
2. On the welcome screen, click **Restore account**.
3. Type the **Recovery phrase**, a **New login** and a **New password**. Or click **I remember my login and password** and type the **Login** and **Password** the account has now.
4. Click **Restore account**.

The screen shows "Looking for your account on *network*…". Your node asks the member nodes it meets which user lives on your node ID. While none of them knows you, the screen says so and the search goes on: the nodes that know you may be offline. Once the account is found, the screen shows your name and how many tweets, followers and followings came back. Then the app signs you in and opens Home. After a restore with the phrase, it first shows your new recovery phrase.

> **Warning:** Do not turn off the computer, put it to sleep or close the app until the restore is over: it can take up to half an hour. On a remote node, keep the server on and the node running.
{: .warning }

To give up, click **Stop and delete the data on this device** in the desktop app. On a remote node, stop the node and remove its data folder: the screen shows the path.

What comes back:

| What | From | Limits |
|---|---|---|
| User ID and profile | Nodes that know you | The copy updated last. |
| Avatar and background | The same nodes | Only if a node still keeps the image. Other nodes keep a copy of your image for 7 days. |
| Tweets | Nodes that keep them, mostly your followers | Only the tweets those nodes saw. A tweet two nodes keep differently is dropped. Images as above. A sponsored tweet comes back as its teaser, without the paid text and media. Replies and videos do not come back. |
| Followers and followings | Every member node your node knows | Only those whose nodes are online during the restore. |
| Node ID | | With the login and password: the same one. With the phrase: a new one, as after a change. |

What does not come back:

- **Private messages.** They are never restored.
- **The wallet.** Import it with the private key you exported: see [Export and import](#export-and-import).
- **Paired phones.** Pair them again.
- **Bookmarks, mutes, filters and settings.** They stay on the old device.

Some limits:

- An older account that never changed its login and password is found by them, not by the phrase.
- If you type a login and password or a phrase that the account has changed since, the restore stops with an error. Use the current ones.
- Do not sign up again with the old login and password instead of restoring: that gives a new, empty account with a new user ID.

## Settings stored with the account

These settings live in the encrypted database and move with it:

- **Settings → Network**: listen address, port, bootstrap peers. When set, they override the matching flags and environment variables (see [Configuration reference](running-a-node.md#configuration-reference)). If the new machine needs a different port or address, change it there after signing in.
- **Settings → Email notifications** (including your SMTP password), **Bridge gateway**, **Sponsored tweets**, **Rate limiting**, **Wallet backend**.
- Blocks, mutes, keyword filters and the list of paired devices.

## What cannot be recovered

| Situation | Result |
|---|---|
| Forgotten login or password, with the recovery phrase | Set new ones: see [Forgot the login or password](#forgot-the-login-or-password). |
| Forgotten login or password, no phrase | No reset exists. The database cannot be opened, and the account cannot be restored. |
| Database lost, no backup | Restore with the phrase or the login and password brings back what other nodes keep: see [Restore without a backup](#restore-without-a-backup). Private messages, the wallet, bookmarks and settings are gone. |
| Phone lost | Nothing to recover: the phone held no account data. Remove it in **Settings → Devices**. |

## Export and import

The data archive described above (**Settings → Where is my data?**) is a full copy of your node's database for backups and moves; it is not a portable format that other software can read. The only import of outside data is **Import tweets from X** (Home screen or **Settings**): it reads the `.zip` of your X data archive and adds your original tweets with up to four photos each. Replies, retweets, GIFs and videos are skipped. Keep the archive if you may need to import it again into a new account.

The wallet page has **Show private key**, which shows the TRON key so you can use the wallet in another TRON app. Keep the key: a restore without a backup does not bring the wallet back. A change of login and password keeps the same wallet.

## Wipe an account

In the desktop app: **Settings → Where is my data? → Delete data**. The **Delete my data** button unlocks only after you type your username in full. The app stops the node, deletes the data folder together with the `storage.<date>` folders left by earlier imports, and restarts as on the first launch. Export an archive first if you may need the data again.

By hand, or on a remote node: stop the node and delete `<base>/<network>/storage/` (or the whole `<base>/<network>/` folder). Do not delete it while the node runs: a node whose folder disappears stops on purpose. This removes the data from this machine only; copies of public posts that other nodes received are outside your control.

## See also

- [Getting started](index.md)
- [Running a node](running-a-node.md)
- [Storage](../storage.md)
- [Security](../security.md)
- [FAQ](../faq.md)
