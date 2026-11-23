# Connections

Ekipad can reach your Mac three ways, and by default it uses all of them at once. You don't need a router, a
hotspot or an internet connection.

| Link | What it needs | Good for |
|---|---|---|
| **Bluetooth LE** | Bluetooth on, on both devices | Works with no Wi-Fi at all. Nothing to pair in System Settings. |
| **Peer-to-peer Wi-Fi** | Wi-Fi switched **on** on both devices (it doesn't have to be joined to a network) | The fastest wireless link, and the one screen sharing uses. It's the same radio AirDrop uses. |
| **USB cable** | The iPhone plugged into the Mac | The lowest latency. Works even with Wi-Fi and Bluetooth off. |

## How the links work together

Every input is sent over each link that's up, and the Mac keeps whichever copy arrives first. If one link drops,
play carries on over the others without a hiccup.

**With the USB cable plugged in**, the controls go over the cable only, and Bluetooth and Wi-Fi wait on standby
(**STBY**). They stay connected and keep the Mac up to date a couple of times a second, which saves battery and
keeps the phone cooler. If the cable is pulled or stops answering, the wireless links take over instantly.

## The Link setting

On the phone, **Settings → Link** chooses which links Ekipad uses:

| Choice | Uses |
|---|---|
| **AUTO (ALL)** (default) | Bluetooth, Wi-Fi and the USB cable together |
| **BLUETOOTH** | Bluetooth only |
| **WI-FI** | Peer-to-peer Wi-Fi only |
| **USB CABLE** | The cable only |

Leave it on **AUTO (ALL)** unless you have a reason to pick one. If iOS hasn't allowed Bluetooth, the row shows
**BLUETOOTH NOT ALLOWED — CHECK SETTINGS**.

## USB cable

Plug the iPhone into the Mac with a cable while both apps are open. The Mac reaches Ekipad through the same
service Finder uses to talk to iPhones, so no Personal Hotspot or network setup is needed. If the iPhone asks
whether to **Trust This Computer**, tap **Trust**.

On the Mac, the second status tile changes from **Direct Wi-Fi** to **Wi-Fi + USB** (*Peer-to-peer · iPhone on
USB cable*).

## Reading the lights

### On the phone's header

Next to the station sign is a small LED board with one row per link: Bluetooth, Wi-Fi and, while the phone is
plugged into a Mac running Ekipad Host, the cable. Each row has a signal lamp and the round-trip time.

| Shows | Means |
|---|---|
| Green lamp and a time, e.g. `4ms` | Connected, with that round-trip time |
| Yellow lamp | Connecting |
| Yellow lamp and **STBY** | Connected and on standby while the cable carries the controls |
| Red lamp and `---` | Searching for a Mac |
| `OFF` | That link is off (turned off in **Link**, or the radio is off) |

The right end of the station sign shows the Mac's name once connected, or **No Mac yet** before the first pairing.

### On the phone's Departures board

The top of **Settings** is a departure board with one row per link:

| Column | Shows |
|---|---|
| **TYPE** | BT, WI-FI or USB |
| **DESTINATION** | The Mac. Bluetooth shows **ANY NEARBY MAC** until connected. Wi-Fi lists every Mac it found (★ marks the one you're paired with), or **NO MACS FOUND YET**. USB shows **PLUG INTO YOUR MAC** until a cable is in. |
| **VIA** | BLUETOOTH, P2P WI-FI or USB CABLE |
| **PING** | Round-trip time |
| **STATUS** | ● CONNECTED, ▲ CONNECTING, ○ SEARCHING or ✕ OFF |

If Wi-Fi finds more than one Mac, tap **▶ BOARD** on a row to connect to that one.

### On the Mac

- The **status strip** at the top of the window has a **Bluetooth** tile (*Scanning* when it's working) and a
  **Direct Wi-Fi** tile (*Peer-to-peer · no router needed*).
- Each connected phone's **track card** on the Platform page lights a Bluetooth, Wi-Fi and USB icon for each link
  it's using, and shows **● ARRIVED** with the number of packets per second.
- The menu bar menu lists connected phones with their links, e.g. `① iPhone  BT+Wi-Fi+USB`.

## Range and background

The phone and the Mac need to be near each other (Bluetooth or Wi-Fi range, or a cable). Ekipad only connects while
it's open and in front on the phone: it closes its links when it goes to the background, and reconnects when you
return to it. When a phone disconnects, Ekipad Host lets go of every key and button it was holding, so nothing
stays stuck in the game.
