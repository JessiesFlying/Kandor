<p align="center"><img src="logo/kandor-banner.png" alt="Kandor – eGPUs for the Mac Pro 2013, macOS Monterey to Tahoe" width="800"></p>

# Kandor - a whole new world in the cylinder

**External Graphic Cards for the Mac Pro 2013 "Trash Can".**

Kandor gets an external AMD graphics card working on the Mac Pro 2013 from macOS Monterey to Tahoe and the internal
FirePro GPUs keep working as before. It is built on the Monterey project "[Kryptonite](https://github.com/mayankk2308/kryptonite)" and,
like Superman's city in a bottle "Kandor", it is a whole new world in the cylinder.

For more info and help:

- 💬 [Join the JessiesFlying Discord server](https://discord.gg/rAhpJNqaKS)
- ▶️ [Subscribe to JessiesFlying on YouTube](https://youtube.com/JessiesFlying)

> [!IMPORTANT]
> **Issues: only for real problems.** Please open an issue only when something actually doesn't work with Kandor.
> We don't own every eGPU box, graphics card and macOS combination, so we can't promise that we can reproduce or
> fix every problem. Requests to test specific hardware are not accepted.

## 🧰 What you need

- A **Mac Pro (Late 2013)** running macOS Monterey (12), Ventura (13), Sonoma (14), Sequoia (15) or Tahoe (26) –
  which card works on which macOS: [macOS support](#-macos-support)
- A monitor on the Mac Pro's own ports (HDMI, or a Thunderbolt port with a Mini DisplayPort cable). You need it until
  Kandor is set up, and it's the only screen that shows the OpenCore boot menu and the Apple logo: the eGPU monitors
  only turn on at the login screen. Best leave it connected: with the eGPU attached and no monitor on the Mac's own
  ports, the Mac often restarts by itself before macOS starts, sometimes many times in a row (seen on Sequoia and
  Tahoe).
- A Thunderbolt 2 cable and the original **Apple Thunderbolt 2 to Thunderbolt 3 (USB-C) Adapter** (not a third-party one)
- A **Thunderbolt 3 eGPU box**
- A supported **AMD graphics card** (table below)

> [!TIP]
> Not every eGPU box gets along with the Mac Pro. Before you buy one, check [egpu.io](https://egpu.io) for boxes
> that others have used successfully with Thunderbolt 2 Macs. Kandor was tested with a Razer Core X Chroma and an
> Akitio Node Titan.

## 🎮 Graphics cards

| | Cards | AMD family |
|---|---|---|
| ✅ **Tested** | Radeon RX Vega 56 · Radeon RX 580 · Radeon RX 6900 XT (Sequoia, Tahoe) | Vega · Polaris · Navi (RDNA 2) |
| 🟢 **Should work** (same drivers) | RX Vega 64 · Vega Frontier Edition · Radeon Pro WX 9100 · Radeon VII · RX 460 · RX 470 · RX 480 · RX 560 · RX 570 · RX 590 · Radeon Pro WX 4100 / 5100 / 7100 · R9 280X / 290 / 380 / 390 / Fury / Nano · RX 6800 · RX 6800 XT | Vega · Polaris · older GCN · Navi (RDNA 2) |
| 🟡 **Might work** | RX 5500 / 5600 / 5700 (XT) · RX 6600 (XT) | Navi (RDNA 1 and 2) |
| ❌ **Not supported** | RX 540 / 550 (most of them) · RX 580 2048SP · RX 590 GME · RX 6950 XT · RX 6900 XT "XTXH" models · RX 6650 XT · RX 6700 / 6750 XT · RX 6400 / 6500 XT · all RX 7000 and RX 9000 · NVIDIA · Intel Arc | Polaris · Navi (RDNA 2) · RDNA 3 and 4 · other brands |

> [!NOTE]
> **Navi cards: Monterey, Sequoia and Tahoe** (not yet on Ventura and Sonoma). On Sequoia and Tahoe they
> need OCLP 3.0.0-rc.5 or newer – see [macOS support](#-macos-support).

## 🍎 macOS support

| | Monterey (12) | Ventura (13) | Sonoma (14) | Sequoia (15) | Tahoe (26) |
|---|---|---|---|---|---|
| **Vega** | ✅ | 🟢 | ✅ | ✅ | ✅ |
| **Polaris** (RX 400 / 500) | ✅ | 🟢 | 🟢 | ✅ | 🟢 |
| **older GCN** (R9 …) | 🟢 | 🟢 | 🟢 | 🟢 | 🟢 |
| **Navi** (RX 5000 / 6000) | ✅ | ❌ | ❌ | ✅ | ✅ |

✅ tested · 🟢 should work (same drivers), not tested yet · ❌ not supported

- **OpenCore Legacy Patcher (OCLP):** Monterey needs only OpenCore (step 0). Ventura to Sequoia: OCLP's root patch
  (step 3). Tahoe: OCLP **3.0.0-rc.5 or newer** – a pre-release, so download it from
  [OCLP's releases page](https://github.com/dortania/OpenCore-Legacy-Patcher/releases), not "latest" – plus Kandor's
  graphics fix (step 3a). Monterey to Sequoia were tested with OCLP 2.4.1 and 2.5.1. **Navi on Sequoia also
  needs OCLP 3.0.0-rc.5 or newer**: OCLP 2.x has no "AMD Navi" root patch.
- **Polaris and older GCN** use the same AMD driver family as the Mac Pro's own FirePro GPUs: on Ventura and later
  OCLP's root patch for them ("AMD Legacy GCN") is already installed, nothing extra is needed.
- **Navi on Sequoia:** OCLP's "AMD Navi" root patch (step 3) plus Kandor's Kryptonite (step 1), no step 3a. Before
  the root patch the Navi card already shows a picture, but without graphics acceleration. Tested: desktop, Metal,
  OpenCL and system sleep. Not tested: OpenGL, hardware video decoding, more than one eGPU monitor, HDR, long
  load, updating macOS, and changing over from OCLP 2.x.
- **Navi on Ventura and Sonoma is not supported yet.** OCLP 3.0 offers its "AMD Navi" root patch there too, but
  Kandor's Navi display fix only acts on Sequoia and Tahoe, and nobody has tested that combination.
- **What was tested:** with this release (Kryptonite 1.3.1): RX 6900 XT on Sequoia 15.8.3 and Tahoe 26.7.3, both with
  OCLP 3.0.0-rc.5. With 1.3.0: RX Vega 56 on Tahoe 26.7.2 and Monterey 12.7.6. With 1.2.0: Vega on Sonoma and
  Sequoia. The later builds only add changes for Tahoe and Navi, so these results still apply. With earlier builds: Vega on Ventura (1.1.1, before the
  in-memory display fix of 1.2.0, so 🟢 there), RX 580 on Monterey and Sequoia, Navi on Monterey.

### Experimental Thunderbolt 5 eGPU support

Not in the current Kandor download yet; it comes with the next Kryptonite release.

The source build enables the Barlow Ridge fallback with the explicit `-krybarlow` boot
argument. We tested one powered PELADN S-3 (Intel JHL9480), Apple’s Thunderbolt adapter, and an RX 6800 XT on
MacPro6,1 running Tahoe build `25G342`. Cold boots worked on both lower ports of bus 0: receptacle 5
(route `0x3`) and receptacle 6 (route `0x1`). Other enclosures using the same controller remain unverified.
See the [source build notes](src/README.md).

**Monitor input selection.** For direct eGPU output, power on the monitor and manually select its eGPU HDMI
input before a cold boot. If the screen stays blank, check the selected input and disable automatic input switching.

**Updates and recovery.** Use the Mac Pro’s built-in HDMI for macOS updates, OCLP updates, OpenCore configuration,
and recovery. Select that input before startup. In our tests, eGPU HDMI first showed an image late in macOS startup.

To check the hook after boot, run:

```sh
ioreg -p IOService -d 1 -l -w 0 | grep '"KryptoniteBarlowDiagnostics"'
```

`RouteStatus="Installed"` confirms hook installation. With the tested enclosure, `LastDecision="BypassAllowed"`
and `AppleSwitchConstructorResult="ReturnedObject"` indicate successful switch creation. Check Graphics/Displays
for the GPU and Metal support. With the flag disabled, the property is absent. Activation requires the validated
kernel and IOThunderboltFamily binaries. A macOS update can disable the hook until the new binaries are validated
and the patch is updated.

## 🚀 Setup

> [!IMPORTANT]
> **Always switch the eGPU box on first, then the Mac.** Never plug in, unplug or switch on the eGPU while the Mac
> starts up or runs. To change something, shut the Mac down first. Don't use "Disconnect" in the menu bar either.
> Unplugging while the Mac runs logs you out after a few minutes (unsaved work is lost); "Disconnect" crashes the
> Mac. Either way the eGPU stays gone until a restart.

### 0. Monterey only: install OpenCore

Monterey runs on the Mac Pro without [OpenCore Legacy Patcher](https://dortania.github.io/OpenCore-Legacy-Patcher/) (OCLP). If OpenCore isn't installed yet, click **Build and Install OpenCore** in
OCLP first. On Ventura and later it's needed to run macOS anyway.

### 1. Install Kandor

On **Tahoe with a Vega or Navi card**, first install Apple's Command Line Tools:

```
xcode-select --install
```

Download the **Kandor zip file** from the [latest release](https://github.com/JessiesFlying/Kandor/releases/latest) and unzip
it (for example in Downloads). Open Terminal, go into the folder and start the Kandor menu:

```
cd ~/Downloads/Kandor
sudo bash kandor.sh
```

Then choose menu option **#3: "efi"**. It asks before it changes anything and keeps a backup of your EFI. If a step
of the EFI update fails, it puts the EFI back as it was.

> [!NOTE]
> "efi" also adds one kernel patch to OpenCore: OCLP's "Disable Library Validation Enforcement", so macOS Tahoe can
> load Kandor's graphics fix. It is only active on Tahoe and stays in the EFI on the other macOS versions (all
> macOS on the Mac start from the same EFI). Menu option **#5: "shim-patch-revert"** doesn't remove it either.

### 2. Shut down and attach the eGPU

Shut down the Mac, connect the eGPU to one of the **two lower Thunderbolt ports** (the pair next to HDMI), switch the
box on, then start the Mac. With the eGPU attached the Mac takes longer to start, and with some boxes even the
startup chime comes late (about a minute with one of them).

> [!WARNING]
> The upper Thunderbolt ports don't work for the eGPU: with the eGPU there, the Mac doesn't start (no chime).

> [!IMPORTANT]
> **Tahoe with a Navi card:** the Navi card shows no picture until step 3a is done and the Mac has restarted – use
> the monitor on the Mac Pro's own ports until then.

### 3. Install the graphic drivers

Skip this step on Monterey.

> [!IMPORTANT]
> **Navi card on Sequoia or Tahoe:** use OCLP **3.0.0-rc.5 or newer** here (see [macOS support](#-macos-support)).
> OCLP 2.x has no "AMD Navi" patch, and without it the Navi card has no graphics acceleration.

In OCLP, click **Post-Install Root Patch** with the eGPU attached. Open OCLP yourself – it doesn't prompt for a new
card. It lists every patch for this Mac, also those already installed: just click **Start Root Patching**. If OCLP says the system is already patched, click
**Revert Root Patches** first, restart and try again. When OCLP has finished, restart – except on **Tahoe with a
Vega or Navi card**: there **don't restart yet** and go on with step 3a.

### 3a. Tahoe with a Vega or Navi card only

Start the Kandor menu and choose menu option **#4: "shim-patch"**, then restart. The eGPU stays attached.

### 4. Check

```
sudo bash kandor.sh
```

Start the Kandor menu and choose menu option **#1: "status"**. Every line should show a green ✓. 🎉

## 🔁 What to do after updating macOS or OCLP

| After … | do this |
|---|---|
| OCLP **Build and Install OpenCore** | menu option **#3: "efi"** again |
| a macOS update | on Monterey to Sequoia: nothing (OCLP offers its root patch again – install it as in step 3). On **Tahoe with a Vega or Navi card**: in OCLP **Post-Install Root Patch**, **don't restart**, menu option **#4: "shim-patch"**, then restart – as in steps 3 and 3a. With a Navi card the eGPU shows no picture until that is done: use a monitor on the Mac's HDMI port |
| an OCLP root patch (again, or after an OCLP update) | nothing – except on **Tahoe with a Vega or Navi card**: menu option **#4: "shim-patch"** again before restarting |

## 📋 Menu

| | |
|---|---|
| **#0: "credits"** | who made what, license |
| **#1: "status"** | shows the system status, changes nothing |
| **#2: "log"** | collects error logs when something goes wrong, changes nothing |
| **#3: "efi"** | installs Kandor into OpenCore |
| **#4: "shim-patch"** | macOS Tahoe: installs the graphics fix (Vega and Navi) |
| **#5: "shim-patch-revert"** | macOS Tahoe: uninstalls the graphics fix (Vega and Navi) |

## 💡 Tips for Tahoe with a Navi card

- **Turn off system sleep:** `sudo pmset -a sleep 0` (display sleep is fine). After waking from system sleep the
  displays can become unstable.
- **Monitors at the eGPU flicker:** turn HDR off on them.
- **Empty icons in the Dock** on the eGPU monitors after a fresh install: with only the eGPU monitors connected, clear
  the icon cache once:
  ```
  sudo rm -rf /Library/Caches/com.apple.iconservices.store
  rm -rf "$(getconf DARWIN_USER_CACHE_DIR)"{com.apple.dock.iconcache,com.apple.iconservices}
  sudo launchctl kickstart -k system/com.apple.iconservices.iconservicesd; killall Dock
  ```

## 🛟 If something goes wrong

- **The Mac hangs while starting:** hold the power button until it turns off, unplug the eGPU and start the Mac
  again (or pick another macOS in the OpenCore boot menu).
- **The eGPU was unplugged or disconnected via the menu bar while the Mac was running:** the picture freezes or only the mouse
  pointer moves. Wait about 3 minutes – usually the login screen comes back (the eGPU stays off until a restart). If
  nothing changes, hold the power button until the Mac turns off. Then plug the eGPU in, switch it on and start the
  Mac.
- **No picture on the eGPU:** choose menu option **#1: "status"** – the lines marked ✗ or ! tell you what to do.
- **Still stuck:** choose menu option **#2: "log"** and send the file `kandor-log-<date>.zip` it creates in the Kandor folder when you ask for help on the
  [JessiesFlying Discord server](https://discord.gg/rAhpJNqaKS).

Kandor creates the folders `backup` and `logs` next to `kandor.sh`. They stay on your Mac – don't share `backup`.

## ❤️ Credits

Kryptonite by mayankk2308 and mac_editor (with patches by goalque and rgov) · Kryptonite for
Sequoia and Tahoe (the fork Kandor builds on) and Navi support on Sequoia and Tahoe by ne1rom, with assistance from Claude (Anthropic) · Kandor by JessiesFlying, with assistance from Claude (Anthropic) ·
OpenCore and Lilu by acidanthera · OpenCore Legacy Patcher by Dortania.

Who did which part: [AUTHORS](AUTHORS) · licenses: [LICENSE-NOTES.md](LICENSE-NOTES.md) · Kandor is GPL-3.0
([LICENSE](LICENSE)).
