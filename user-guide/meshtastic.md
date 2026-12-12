---
title: Meshtastic Radio
description: How to connect a Meshtastic LoRa board to your Warpnet node so it can reach peers behind NAT over a radio mesh.
---

# Meshtastic Radio

> **Experimental.** This feature is new and off by default. Expect rough edges and report what you find.

When two nodes are both behind NAT, they often reach each other only through a relay, or not at all. With a [Meshtastic](https://meshtastic.org) LoRa board plugged into each of them, the two nodes hear each other on the radio mesh, agree on a moment, and open a direct connection at the same time through both NATs. The radio carries only a few short messages; your posts and chats still go over the internet. How it works inside: [Discovery](../discovery.md#meshtastic-radio).

## What you need

- A Meshtastic board for each node, for example a LilyGo T-Beam, T3 or a Heltec board, with an antenna for your region's band.
- The other node within reach of the same mesh: directly by radio or through other Meshtastic boards that relay packets.
- The desktop app or a remote node. The mobile apps do not use the radio.

> **Warning:** Screw the antenna on before you power the board. Transmitting without an antenna can damage the radio.

## 1. Prepare the board

1. Flash the Meshtastic firmware with the [web flasher](https://flasher.meshtastic.org). If it fails for your board, flash the release from [meshtastic/firmware](https://github.com/meshtastic/firmware/releases) with `esptool`.
2. In the Meshtastic app or CLI, set your **region** and the **radio settings your local mesh uses**. Many meshes use the default `LONG_FAST` preset, but not all; ask your local community. A board with other radio settings hears nobody.
3. Add a channel named `warpnet` with the default key (`AQ==`). With the [Meshtastic CLI](https://meshtastic.org/docs/software/python/cli/):

   ```bash
   meshtastic --ch-add warpnet
   ```

   ```bash
   meshtastic --ch-index 1 --ch-set psk default
   ```

   Use the index the channel actually got: `meshtastic --info` lists the channels. Every Warpnet node uses the same name and key, so boards find each other without exchanging keys.
4. Disconnect the phone app from the board (Bluetooth or USB) and close any web page or CLI that uses it. The board serves one client at a time.

## 2. Connect it to your computer

**USB.** Plug the board in and find its serial port:

| System | Port |
|---|---|
| Linux | `/dev/ttyACM0` or `/dev/ttyUSB0`. The name under `/dev/serial/by-id/` does not change when you plug the board into another socket, so prefer it |
| macOS | `/dev/cu.usbserial-…` or `/dev/cu.usbmodem…` |
| Windows | `COM3` or similar, shown in Device Manager under **Ports** |

On Linux your user needs access to serial ports. Run this once, then log out and back in:

```bash
sudo usermod -aG dialout $USER
```

**Wi-Fi.** A board with Wi-Fi turned on in Meshtastic is reached as `tcp://<board address>`. The port is 4403 unless you add another one, as in `tcp://192.168.1.50:4403`.

## 3. Turn it on in Warpnet

1. Open **Settings → Meshtastic**.
2. In **Board**, enter the serial port or the `tcp://` address.
3. In **Warpnet channel**, enter the index of the `warpnet` channel (1 to 7, default 1).
4. Press **Save** and restart Warpnet. The settings apply at start.

To turn the radio off, clear **Board** and restart.

A remote node can also take the board from flags: `--node.meshrelay.device /dev/ttyACM0 --node.meshrelay.channel 1` (see [Running a node](running-a-node.md#configuration-reference)). The settings page wins over the flags. In Docker, pass the port into the container with `--device /dev/ttyACM0`.

## Check that it works

The node writes what the radio does to its log, every line starting with `meshrelay:`. To see the log of the desktop app, start it from a terminal. Look for:

| Log line | Meaning |
|---|---|
| `board … opened` and `service started on board …` | The node talks to the board |
| `channel N on board … is named "…", not "warpnet"` | Wrong channel index: other nodes will not hear you |
| `failed to open Meshtastic board …` | Wrong port, no permission, or another program holds the board |
| `peer … heard on the radio` | Another Warpnet node is on the mesh |
| `punch to peer … succeeded` | A direct connection was opened |
| `peer … is already connected directly, no punch needed` | Nothing to do: the two nodes already reach each other |

If no peer is ever heard, either no other Warpnet node is in range, or your radio settings differ from the mesh's.

## Good to know

- **Visible on the air.** Your node broadcasts its peer ID on the `warpnet` channel. The channel key is public, so anyone in radio range can see that a Warpnet node is there. Your IP addresses go only in direct messages to the node you connect with.
- **Board lost.** If the board is unplugged while Warpnet runs, the node goes on without radio until the next start.
- **No board, no harm.** If the board is missing or misconfigured, the node logs an error and works as usual.
- **Radio rules.** LoRa bands have legal limits on power and airtime that differ by country. Meshtastic's region setting applies them; set it correctly.

## See also

- [Discovery](../discovery.md#meshtastic-radio): what the node does with peers heard on the radio
- [Network and transport](../network.md): relays and hole punching over the internet
- [Running a node](running-a-node.md): flags and logs
