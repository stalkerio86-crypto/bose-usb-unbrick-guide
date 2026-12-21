# [GUIDE / SOLVED] How I fixed Bose Sport Earbuds flashing Red & White (USB force-reflash 2.0.7)

> **⚠️ IMPORTANT — READ FIRST:**
> **Do this ONLY AFTER replacing the batteries (both earbuds — Varta CP1254 — AND the charging case battery)!**
> If the batteries are dead/degraded, flashing will fail or can permanently brick the earbuds mid-transfer. Make sure each earbud cell reads ~3.7–3.8V+ and the case battery is healthy before starting.

If your **Bose Sport Earbuds** (`USB PID 0x402D`, codename `revel`) are stuck in the **red and white flashing loop** even after swapping the batteries, `btu.bose.com` normally redirects to `/device/na-ota-page` ("Your product is up-to-date, Version 2.0.7") and refuses to re-flash over USB.

You **can** force-reflash the official signed Bose `2.0.7` firmware over USB and clear the error lock.

---

## What you need
- **Replaced batteries (both earbuds CP1254 + charging case battery)** and clean contacts.
- Windows PC + **USB data cable** (not charge-only).
- **Bose Updater** installed from `https://btu.bose.com`.
- **Fiddler Classic** (free): `https://www.telerik.com/fiddler/fiddler-classic`

---

## Step 1: Create `index.xml`

Save this file as `index.xml` (e.g., `C:\bose_revel\index.xml`):

```xml
<INDEX REVISION="01.00.00">
    <DEVICE ID="0x402D" PRODUCTNAME="Earbuds 500" USE_CLOUD="0">
        <HARDWARE REVISION="01.00.00">
            <RELEASE HTTPHOST="downloads.bose.com" LANGUAGES="en-us,es-mx,de,it,fr,zh-cn,nl,ja,pt-br,ru,pl" REVISION="2.0.8-fb87694" URLPATH="/ced/bose_music_china/revel/">
                <IMAGE CRC="0x3A15D305" FILENAME="revel_2x1_rom_spin_encrypted_prod_2.0.7-fb87694.bin" LENGTH="6144812" NOFORCE="0" REVISION="2.0.8-fb87694" SUBID="0"/>
            </RELEASE>
        </HARDWARE>
    </DEVICE>
</INDEX>
```

*Why this works:* Bose's global `index.xml` sets `USE_CLOUD="4"` (blocking USB flashing). Setting `USE_CLOUD="0"`, `NOFORCE="0"`, using the real `LENGTH="6144812"` / `CRC="0x3A15D305"` of Bose's official signed `2.0.7` binary, and spoofing `REVISION="2.0.8-fb87694"` unlocks `echo1-device-page` and triggers a force-reflash.

---

## Step 2: Configure Fiddler Classic

1. Open **Fiddler Classic** → **Tools → Options → HTTPS**:
   - Check **`Capture HTTPS CONNECTs`** and **`Decrypt HTTPS traffic`**.
   - Accept installing Fiddler's local root certificate.
2. Open the **AutoResponder** tab on the right:
   - Check **`Enable rules`** and **`Unmatched requests passthrough`**.
   - Click **`Add Rule`**:
     - Top field (no `EXACT:` prefix): `/ced/revel/index.xml`
     - Bottom field: **`Find a file...`** → select your `index.xml`.
   - Click **`Save`**.

---

## Step 3: Flash over USB

1. **Fully exit Bose Updater** from the system tray and relaunch it.
2. Connect the charging case (with both earbuds firmly seated and lid closed) via USB.
3. Open **`https://btu.bose.com`**.
   - It will open `btu.bose.com/device/echo1-device-page` with a green **`Update Now` (Version 2.0.8)** button.
4. Click **`Update Now`** and **DO NOT disconnect** for **~30–35 minutes** (approx. 27 min transfer + 5 min DFU/reboot). You can monitor live progress in `%TEMP%\BoseUpdater.log`.

---

## Step 4: Expect "Update failed" at the very end (that means SUCCESS!)

After DFU and reboot finish, `btu.bose.com` will show **"Update failed"**.
In `%TEMP%\BoseUpdater.log` you'll see:
`Expecting version to be 2.0.8, read 2.0.7`

That is **100% expected** because we spoofed `2.0.8` to flash the official signed `2.0.7` firmware. The red-and-white error lock is now cleared!

---

## Step 5: Clean up
Close Fiddler Classic and remove its temporary root certificate via **Tools → Options → HTTPS → Actions → Reset All Certificates**.

*Disclaimer: Do at your own risk. This flashes Bose's official signed 2.0.7 binary directly from `downloads.bose.com`.*
