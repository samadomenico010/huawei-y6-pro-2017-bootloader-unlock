# Huawei Y6 Pro 2017 (SLA-L02) — Free Bootloader Unlock via Qualcomm EDL/Firehose

> **Tested only on:** Huawei Y6 Pro 2017, model **SLA-L02**, Qualcomm Snapdragon 425 (MSM8917), stock Android 7.0 / EMUI 5.1.
> It **might** work on close siblings (SLA-L03, SLA-L22, SLA-TL00/TL10/AL00) since they appear to share the same hardware platform, but this has **not** been verified on any of them. If you try it on a different model/variant, you are on your own — go in expecting it might not work, and read everything before you start.

> **Tested only on Linux (Debian).** The Windows section below is **untested** — commands are given for reference only. Proceed at your own risk on Windows, and please open an issue if you confirm or deny it works.

---

## ⚠️ Read this before doing anything

- This procedure **wipes all user data**. Back up anything important off the phone first.
- This procedure requires **opening the phone and physically shorting two points on the motherboard**. If you get the points wrong, or short the wrong thing, you can damage the board.
- Writing to `sbl1`, `tz`, `rpm`, and `aboot` touches the device's **boot chain**. A bad write to any of these **can hard-brick the phone**. Full backups of every partition you touch are mandatory before you write anything, and this guide will not proceed without them.
- This was successfully carried out end-to-end on one SLA-L02 unit (sbl1 → tz → rpm → aboot all flashed and verified). It is **not** a universally confirmed method — no third party is known to have publicly confirmed this exact procedure on this exact device family prior to this write-up.
- Never submit your phone's IMEI to any website offering to "generate a free unlock code" — Huawei's official unlock service was discontinued on 25 July 2018, and no legitimate free online generator exists. These are scams.
- You are doing this at your own risk, on hardware you own. The author and contributors take no responsibility for bricked devices.

If any of this makes you uneasy, stop here. If you're comfortable with the risk, continue.

---

## Why this method (and not the official one)

Huawei's bootloader-unlock-code web service (IMEI/account based) was shut down in July 2018, so there is no legitimate way to request an unlock code from Huawei anymore. For this specific device there is also no local partition (like MediaTek's `proinfo`) that can simply be read or patched to extract/forge a valid code — on this chipset the device's `devinfo` partition was checked and found to carry no recognizable lock-state flag to patch.

That leaves two realistic free options:

1. **ADB-driven brute force of the fastboot unlock code** — slow (hours to days), non-destructive, but not covered by this guide (not what was used here).
2. **Qualcomm EDL (Emergency Download Mode) / Firehose direct partition write** — this is the method documented below. It bypasses the unlock-code check entirely by writing a pre-unlocked boot chain directly to the relevant partitions over USB while the phone is in its 9008 BootROM mode.

Paid tools (DC-Unlocker, HCU Client, roughly €7–19) exist and would also work, but this guide only covers the free route.

---

## What you'll need

### Hardware
- The phone, opened (back cover removed, battery connector accessible).
- A way to short two test points on the motherboard momentarily (a pair of tweezers, a jumper wire, or similar) while plugging in a USB cable.
- A USB cable (a short, good-quality, data-capable cable — not a charge-only one).
- A Linux PC (Debian/Ubuntu-based tested; other distros should work with adjustments).

### Software / files
All of the following are provided in this repository (see the `/loader` and `/images` folders) rather than linked to a third-party host, so that the exact files that were confirmed to work on this device stay available in one place:

- `loader/emmc_firehose_SLA-AL00.mbn` — the Firehose loader confirmed working against this phone. **Source:** a GSM-Forum thread titled *"Huawei SLA-L22, Firmware Dump!!!"*, posted by forum member **teokarafou** (17 Sept 2019), who bundled a full SLA-L22 firmware dump together with this loader. Credit to teokarafou for originally sourcing and posting this file.
- `images/sbl1.mbn`, `images/tz.mbn`, `images/rpm.mbn`, `images/aboot.mbn` — the partition images that were flashed. **Source:** [`SLA-LXX.zip`](https://raw.githubusercontent.com/werasik2aa/UnlockedHuaweiBootloader/master/SLA-LXX.zip), from the GitHub repo [werasik2aa/UnlockedHuaweiBootloader](https://github.com/werasik2aa/UnlockedHuaweiBootloader). This is a **separate source from the Firehose loader above** — not the same GSM-Forum dump, and not bundled with it.

⚠️ **Only use these files on a device that matches the identity check in Step 2.** Flashing boot-chain partitions built for a different exact hardware/firmware combination onto a non-matching device is a common cause of hard bricks.

⚠️ **Extra scrutiny for `sbl1`/`tz`/`rpm`/`aboot`:** these come from a third-party repository, not from Huawei directly. Before flashing boot-chain partitions with any downloaded binary, verify what you can about the source yourself (repo activity, other users' reports, file hashes) rather than trusting a single convenient match — this is good practice for this kind of file regardless of where it comes from.

- **EDL client:** [bkerler/edl](https://github.com/bkerler/edl) — open-source Linux client for the Qualcomm Sahara/Firehose protocol.

  > ⚠️ This is a third-party tool. Review it yourself before running it with root privileges, as you should with any flashing tool.

---

## Step 1 — Set up the EDL tool on Linux

```bash
git clone https://github.com/bkerler/edl.git ~/edl-tool
cd ~/edl-tool
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Add a udev rule so your user can access the device in EDL mode without root juggling every time:

```bash
sudo tee /etc/udev/rules.d/53-qcom-edl.rules <<'EOF'
SUBSYSTEM=="usb", ATTR{idVendor}=="05c6", MODE="0666"
EOF
sudo udevadm control --reload-rules && sudo udevadm trigger
```

If you hit a `ModuleType`/`types` import error from `seriallib.py` when running the tool, add `from types import ModuleType` as the first import in that file — this was a known bug in some checkouts at the time of writing.

---

## Step 2 — Open the phone and find the short points

With the phone powered off, remove the back cover and **disconnect the battery connector** before doing anything else (do not leave the battery connected while shorting test points).

The two test points are located on the **top side of the motherboard**, just below the large square EMI shield/metal can in the center of the board, and just to the left of the battery flex connector. See the labeled photo in this repository (`images/test_points.jpg`) — the two pads are circled and marked "Short these."

![Test points](images/test_points.jpg)

> If your board's layout or markings differ noticeably from the one pictured, stop and double-check before shorting anything — this was only verified on an SLA-L02 board.

---

## Step 3 — Enter EDL (9008) mode

1. Make sure the phone is fully powered off and the battery is **disconnected**.
2. Plug the USB cable into your PC but **not yet into the phone**.
3. Short the two test points with your jumper/tweezers, and **while holding the short**, plug the USB cable into the phone.
4. Keep the short held for a second or two after plugging in, then release.

Check that the phone enumerated in EDL/QDL mode:

```bash
lsusb | grep 05c6
```

You should see something like `Qualcomm, Inc. Gobi Wireless Modem (QDL mode)` or `05c6:9008`.

---

## Step 4 — Confirm the loader works and read the partition table

```bash
cd ~/edl-tool
source venv/bin/activate
LOADER="/path/to/this/repo/loader/emmc_firehose_SLA-AL00.mbn"

python edl.py printgpt --loader="$LOADER"
```

If this prints a full GPT/partition table with no protocol errors, the loader is working against your device. If it hangs after `32-Bit mode detected.` with no further progress, the loader does not match your chip/signing — do not proceed; that is not this device's loader working.

---

## Step 5 — Back up every partition you are about to touch (mandatory)

Do **not** skip this. Back up each partition individually and confirm the files are non-trivially sized before continuing:

```bash
python edl.py r sbl1  ~/backup_sbl1.bin  --loader="$LOADER"
python edl.py r tz    ~/backup_tz.bin    --loader="$LOADER"
python edl.py r rpm   ~/backup_rpm.bin   --loader="$LOADER"
python edl.py r aboot ~/backup_aboot.bin --loader="$LOADER"

ls -l ~/backup_sbl1.bin ~/backup_tz.bin ~/backup_rpm.bin ~/backup_aboot.bin
```

Copy these backup files somewhere else (a second drive, another machine) before writing anything. If a write goes wrong, these are how you recover.

---

## Step 6 — Flash the boot-chain partitions

Flash and verify each partition **one at a time, in this order**: `sbl1` → `tz` → `rpm` → `aboot`. Do not move to the next partition until the current one verifies correctly.

> **Important note on verification:** the full-partition read-back will be *larger* than the image file you flashed (the partition includes padding). A `cmp` between them will report an EOF mismatch at the end of the image file — **this is expected and not a failure**. Only compare the overlapping region, using the image file's own size:

```bash
IMG="/path/to/this/repo/images/sbl1.mbn"

python edl.py w sbl1 "$IMG" --loader="$LOADER"
python edl.py r sbl1 ~/verify_sbl1.bin --loader="$LOADER"

SIZE=$(stat -c%s "$IMG")
cmp -n "$SIZE" "$IMG" ~/verify_sbl1.bin && echo "sbl1 OK" || echo "sbl1 MISMATCH — STOP, restore from backup_sbl1.bin"
```

Repeat the same pattern for `tz`, `rpm`, and `aboot`, substituting the filename and backup name each time. If any step reports a mismatch, **stop immediately** and restore that partition from its backup before doing anything else:

```bash
python edl.py w <partition> ~/backup_<partition>.bin --loader="$LOADER"
```

---

## Step 7 — Reset and verify the unlock

```bash
python edl.py reset --loader="$LOADER"
```

Reconnect the battery, close the phone up (or leave it open until you've confirmed success), and boot it into fastboot (hold Vol- + power while plugging in USB), then:

```bash
fastboot devices
fastboot oem get-bootinfo
```

You're looking for **`Lock state is unlock`** in the output.

---

## If something goes wrong

- If any single partition fails verification, restore **only that partition** from its backup and re-check before touching anything else.
- If the phone doesn't boot after the full sequence but still responds in EDL mode, you can restore all four partitions from your Step 5 backups to return to the exact pre-unlock state, then start over.
- If the phone doesn't respond in EDL, fastboot, or at all, your recovery options are limited — this is the brick scenario the backups and one-at-a-time verification in this guide are meant to prevent.

---

## Windows

This entire procedure was only tested on Linux. In principle the same `bkerler/edl` tool and driver stack (with the Qualcomm QDL/9008 USB driver installed) can be used on Windows, and the commands would be largely the same (`python edl.py ...`), but **this has not been tried or confirmed on Windows for this device**. If you attempt it on Windows, you're the first data point — consider opening an issue in this repository with your results either way.

---

## Credits

- Procedure documented and tested by [@samadomenico010](https://github.com/samadomenico010).
- EDL client by [bkerler](https://github.com/bkerler/edl).
- Firehose loader originally sourced and posted by GSM-Forum member **teokarafou**, from the thread *"Huawei SLA-L22, Firmware Dump!!!"* (17 Sept 2019).
- `sbl1.mbn` / `tz.mbn` / `rpm.mbn` / `aboot.mbn` sourced from [`SLA-LXX.zip`](https://raw.githubusercontent.com/werasik2aa/UnlockedHuaweiBootloader/master/SLA-LXX.zip) in [werasik2aa/UnlockedHuaweiBootloader](https://github.com/werasik2aa/UnlockedHuaweiBootloader).

