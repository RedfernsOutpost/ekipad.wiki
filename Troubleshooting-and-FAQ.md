# Troubleshooting and FAQ

Still stuck? Get in touch through the [support page](https://redfernsoutpost.com/ekipad/) or
[open an issue](https://github.com/RedfernsOutpost/ekipad/issues).

## Connecting

### The phone says WAITING FOR A MAC — OPEN EKIPAD HOST

The phone can't find Ekipad Host. Check these in order:

1. **Ekipad Host is running.** Look for the controller icon in the Mac's menu bar. If it isn't there, open Ekipad
   Host from Applications. (Turn on **Open at Login** in that menu so it's always there.)
2. **Ekipad is open and in front on the phone.** It disconnects in the background and reconnects when you return.
3. **Permissions are allowed on both devices.**
   - iPhone: **Settings → Privacy & Security → Bluetooth** and **→ Local Network**, both on for Ekipad. The Link
     row on the Departures board says **BLUETOOTH NOT ALLOWED — CHECK SETTINGS** if Bluetooth is off for Ekipad.
   - Mac: the **Bluetooth** tile in Ekipad Host should say *Scanning*. If it says *Allow in Settings*, turn
     Ekipad Host on in **System Settings → Privacy & Security → Bluetooth**. Also check **Local Network** there.
4. **Bluetooth and Wi-Fi are on** on both devices. Wi-Fi doesn't have to be joined to a network.
5. **The devices are near each other.**
6. **Settings → Link is AUTO (ALL).** If it's set to a single link that isn't available, nothing connects.
7. **Try the USB cable.** It works without Wi-Fi or Bluetooth.

If Ekipad Host isn't installed yet, the banner has a **Send to Mac** button that shares the download link.

### The phone says WAITING AT THE GATE

The Mac sees the phone but hasn't let it in yet. Click **Allow** on the striped banner in Ekipad Host's window, or
choose **Allow *iPhone* at the gate** from the menu bar icon. See [Pairing](Pairing).

### The phone says THIS MAC TURNED THIS IPHONE AWAY

Someone clicked **Deny** on the Mac, or the phone was revoked. After a deny, the Mac ignores that phone for about
ten minutes; quit and reopen Ekipad Host to clear it sooner. Then pair again.

### The phone says THIS MAC'S KEY CHANGED — SCAN ITS QR CODE AGAIN

The Mac presents a different key from the one the phone remembers. Open the **Gate** page on the Mac and scan the
Boarding Pass QR code with **Settings → Scan QR**.

### Bluetooth doesn't reconnect

Ekipad Host scans again every so often, so a phone that went away and came back is usually picked up within a few
seconds. If it isn't:

- Switch away from Ekipad on the phone and back. The phone stops advertising in the background and starts again
  when it's in front.
- Check that the Mac's **Bluetooth** tile says *Scanning*.
- Meanwhile, Wi-Fi or the cable keep you playing: with **Link** on **AUTO (ALL)** the other links carry on by
  themselves.

### The USB cable doesn't connect

- **Settings → Link** must be **AUTO (ALL)** or **USB CABLE**.
- Ekipad must be open on the phone. The Mac keeps retrying until it is.
- If the iPhone asks whether to **Trust This Computer**, tap **Trust**.
- Use a cable that can sync, not one that only charges.
- When it works, the phone's header grows a third row with a cable icon, the Departures board's USB row says
  **● CONNECTED**, and the Mac's second tile reads **Wi-Fi + USB**.

### The camera says CAMERA IS OFF FOR EKIPAD

You declined the camera earlier. Tap **Open Settings** to allow it, or pair with the pictogram code instead
(**Settings → Pairing → Pictogram Code**).

## Versions

### UPDATE EKIPAD HOST ON YOUR MAC TO CONNECT

The iPhone app is newer than the Mac app. Update Ekipad Host: the phone's banner has a **Send update to Mac**
button, and the Mac shows **A phone needs a newer Ekipad Host** with a **Download Update** (or **Check for
Updates**) button. Download it, quit Ekipad Host, and replace the app in Applications.

### UPDATE EKIPAD ON THIS IPHONE (APP STORE) TO CONNECT

The Mac app is newer than the iPhone app. Update Ekipad from the App Store. The Mac shows **A phone needs a newer
Ekipad**.

## Games and output

### The virtual controller is missing or greyed out

Look at the **Virtual Pad** tile in Ekipad Host's status strip:

- **Needs Key Output:** click **Allow** and turn Ekipad Host on in **System Settings → Privacy & Security →
  Accessibility**. Ekipad Host notices within a few seconds and the tile turns to *HID gamepad ready*.
- **Unavailable:** the virtual controller needs **macOS 15** or later. On macOS 14, use a keyboard route.
- **Key Output is on in System Settings, but Ekipad Host still says it needs permission** (this can happen after
  replacing the app with a new version): in **Privacy & Security → Accessibility**, select Ekipad Host, remove it
  with **−**, then click **Allow** in Ekipad Host again and turn it on.

### A game doesn't react to the phone

1. **Check that presses arrive.** On the Platform page, the phone's card shows a small picture of the controller
   that lights up as you press. If it doesn't, it's a connection problem (see above).
2. **Check the route.** The **ROUTE** menu on the card says what the phone is driving. If an auto-switch rule is
   active, the card shows **▶ GAME ROUTE**.
3. **Try the other kind of route.**
   - Games that need a gamepad (most Steam games, gamepad-only games): use **Xbox Controller (virtual)**. If a
     game or emulator misbehaves with it, try **Generic Gamepad (virtual)**.
   - Games that only take the keyboard: use a keyboard route such as **WASD PC Game**, or make one on the Routes
     page. Keys go to the app in front, so click into the game first. Emulators need their keys bound once to
     match **Emulator P1**/**P2**.
4. **Look in the game's settings** for a controller or input option.

### A and B (or X and Y) feel swapped

With the virtual Xbox controller, Ekipad maps face buttons **by position**: the bottom button is the game's A,
the right button its B. So the button you press is the one shown on screen, even though Ekipad's own labels follow
the older layout with A on the right. See
[Routes and Controller Modes](Routes-and-Controller-Modes#xbox-controller-virtual). With a keyboard route, change
the bindings on the Routes page.

### A key seems stuck

Choose **Release all keys** from the menu bar icon. Ekipad Host also lets go of everything when a phone
disconnects or when it quits.

### A stick drifts

Raise **Settings → Deadzone** on the phone.

### Which phone is which?

Click **Buzz** on a track card and that phone vibrates. With **Settings → Rings → MAC TRACK**, each phone's rings
take its track colour, and the **EK** badge on the header shows its track number.

### Screen mode shows SCREEN SHARING IS OFF OR NOT ALLOWED ON THIS MAC

Turn on the **Screen Share** switch in Ekipad Host, and allow Screen Recording if the tile asks. Screen mode needs
Wi-Fi on. See [Mouse and Screen](Mouse-and-Screen).

## FAQ

**Why do I need an app on the Mac?**
iOS doesn't let apps act as a Bluetooth game controller, so the phone can't pair with the Mac like a real gamepad.
Ekipad Host receives the input and presents it to macOS as a virtual controller, or as keyboard and mouse.

**Why isn't Ekipad Host on the Mac App Store?**
The Mac App Store doesn't allow apps that create a virtual game controller or send keyboard and mouse input. Ekipad
Host is signed with Developer ID and notarized by Apple instead, and downloads from
[GitHub Releases](https://github.com/RedfernsOutpost/ekipad/releases/latest).

**Do I need Wi-Fi or the internet?**
No. Bluetooth works with no Wi-Fi at all, peer-to-peer Wi-Fi only needs Wi-Fi switched on, and the cable needs
neither. The only internet request is Ekipad Host's optional update check.

**How many players?**
Up to four phones at once, each on its own track (EK 01 to EK 04) with its own route.

**Can I use it without a Mac?**
You can browse the pad, edit layouts and take the tour, but to control anything the phone needs Ekipad Host on a
Mac.

**What data does Ekipad collect?**
None. No accounts, no analytics, no ads, no servers. Your settings, layouts and keys stay on your devices, and
input only travels between your phone and your own Mac. Details: [Privacy Policy](https://redfernsoutpost.com/ekipad/privacy/).
