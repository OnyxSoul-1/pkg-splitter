<p align="center">
  <img src="icon0.png" alt="PKG SV" width="100%">
</p>

# PKG Splitter + PKG Vault

Move a **big PS4 game PKG** (for example 40 GB) onto a PS4 using a **small USB drive** (for example 8 GB), one piece at a time.

This project has **two tools that work together**:

| Tool | Where it runs | What it does |
|------|---------------|--------------|
| **PKG Splitter** (web) | In your browser, on your PC | Cuts a big PKG into smaller parts. It only cuts. It does **not** join anything. |
| **PKG Vault** (PS4 app) | On your PS4, with the PS4 controller | Saves the parts from the USB to the PS4 drive, joins them **inside the PS4**, and makes the final PKG ready to install. It can also receive the files over the network instead of a USB drive. |

> Made by **OnyxSoul-1** · built with Claude and DeepSeek

---

## How it works

```
 PC (web tool)                 USB drive                  PS4 (PKG Vault app)
 ─────────────                 ─────────                  ───────────────────
 big game.pkg  ──split──►  game.pkg.0   ──plug in──►  copy to PS4 drive
                           (then game.pkg.1, .2 ...)   (repeat for every part)
                                                              │
                         OR
                         over your network (HTTP)             v
                         http://PS4-IP:8080            copy/receive files
                                                              │
                                                         press Join (only for split parts)
                                                              ▼
                                                  /data/pkg_vault/FULL_GAME.pkg
                                                              │
                                                    install with Package Installer
```

---

## What you need

- A **jailbroken PS4** that can install homebrew PKG files and run homebrew apps (the app was made for a GoldHEN setup).
- A **USB drive**. Use **exFAT**. FAT32 cannot hold files of 4 GiB or bigger. USB is no longer the only way to move files: PKG Vault can also receive them over your network.
- A PC or Chromebook with a browser.
- **Free space on the PS4.** While joining, the PS4 holds all the parts **and** the final file, so you need about **2× the game size** free. The install itself needs more space after that.
- The game PKG must be a game **you own**.

---

## Part 1: Split the game (web tool)

1. Open the web tool: **https://onyxsoul-1.github.io/pkg-splitter/**
2. Choose your game PKG file.
3. Split it into parts and save them to your USB drive.
4. Check the part names. They **must end in a plain number**:

   ```
   game.pkg.0
   game.pkg.1
   game.pkg.2
   ...
   ```

   Names like `game.pkg.part1` will **not** sort correctly on the PS4.

5. Put **one part (or a few) on the USB at a time**, if your USB is small.

---

## Part 2: Get the PS4 app (PKG Vault)

### Option A: Download the ready build

1. Open the **Actions** tab of this repo.
2. Click the **latest run with a green check**.
3. Scroll down to **Artifacts** and download **`final-pkg`**.
4. The download is a **ZIP file**. **Unzip it.** Inside is **`final.pkg`**. That is the real PKG.
   (A ZIP renamed to `.pkg` will **not** install.)
5. Rename `final.pkg` if you like (the PS4 does not care about the file name).

### Option B: Build it yourself

1. **Fork** this repo.
2. Make sure these files are in the main folder: `pkg_vault.c`, `icon0.png`.
3. Make sure `.github/workflows/build.yml` is there.
4. Any commit starts the build. Open the **Actions** tab, wait for the green check (1 to 2 minutes), then download **`final-pkg`** as in Option A.

### Install the app on the PS4

Install `final.pkg` the same way you install any homebrew PKG (copy it to a USB drive or the PS4 and use your Package Installer). After that, **PKG Vault** shows on the home screen with a red safe and saw-blade icon.

---

## Part 3: Use PKG Vault

Open **PKG Vault**. You get a menu screen. Use the **PS4 controller**:

| Button | What it does |
|--------|--------------|
| **D-pad Up / Down** | Move in the menu |
| **X** | Select |
| **O** | Exit the app |

### Menu

| Option | What it does |
|--------|--------------|
| **Copy parts from USB** | Copies every part on the USB to the PS4 drive. A progress bar shows the copy. |
| **Join parts into FULL_GAME.pkg** | Joins all saved parts (in number order) into one file. |
| **Delete FULL_GAME.pkg** | Deletes the joined file to free space. |
| **Browse for USB folder (MANUAL)** | Lets you point the app at a USB folder by hand. |
| **Web transfer (start/stop)** | Starts a small upload server inside PKG Vault, so files can be copied over your network instead of USB. You open `http://<PS4-IP>:8080` on the PC. |
| **Exit** | Closes the app. |

The right side of the screen shows:

- how many parts are **saved on the PS4** (and their names and sizes),
- whether the **USB** is found and how many parts are waiting,
- whether **FULL_GAME.pkg** exists,
- whether **Web transfer** is running and which port to use.

### Move files over the network instead of USB

This is the fast and easy path. A USB stick is only limited by plug time; the network path is usually much faster and never has the "USB: not found" problem. FTP would not be faster either, because HTTP and FTP go through the same network and the same PS4 disk.

1. Open **PKG Vault** and choose **Web transfer (start/stop)**, then press **X**.
2. The screen shows **WEB TRANSFER ON** and port **8080**.
3. Find the PS4's own IP: on the PS4, go to **Settings > Network > View Connection Status**. If the PS4 shows `192.168.1.50`, open `http://192.168.1.50:8080` on your PC. You will see a page with a file picker.
4. Pick either:
   - the whole game PKG (any size; it is saved to `/data/pkg_vault/FULL_GAME.pkg` and you can skip the Join step), or
   - the split parts (`game.pkg.0`, `game.pkg.1`, ...), which are saved one at a time. Upload them all, then go back to the PS4 and choose **Join parts into FULL_GAME.pkg**.
5. Keep PKG Vault open until the upload page shows **Saved**. You can follow the progress bar in the app.
6. Press **X** on **Web transfer (start/stop)** again when you want to stop the server.

Both split parts and full PKGs of any size are supported. A full PKG needs the PS4 to have space for it once, but it does **not** need the join step and it does not need a second copy; split parts still use the join step and need about **2× the game size** free while joining.

Make sure the PC and the PS4 are on the same network. Use a wired Ethernet connection if you want the best speed. Wi-Fi works, but 2.4 GHz Wi-Fi is slow; 5 GHz or wired is better. The app does not print the IP address by itself, so check PS4 Settings > Network > View Connection Status and type it into the browser. If you see a black progress bar for a long time, check the drive/network instead of force-closing the app.

### Step by step

1. Plug in the USB with **part 1**. Open PKG Vault.
2. Wait for **"USB: 1 part(s) waiting"**, choose **Copy parts from USB**, press **X**.
3. Wait for **"Copied 1 part(s) to the PS4"**, then **unplug the USB**.
   Do not unplug while the progress bar is moving.
4. Plug in the next USB (or the same USB with the next part) and **Copy** again.
   The saved parts stay on the PS4 even if you close the app.
5. Repeat until **all parts** are saved. The screen shows **"Saved on PS4: N part(s)"**.
6. Choose **Join parts into FULL_GAME.pkg**, press **X**, and wait for
   **"Join complete! FULL_GAME.pkg is ready."**
7. Press **O** to exit PKG Vault.

### Install the game

1. Open your **Package Installer**.
2. Choose the file **`/data/pkg_vault/FULL_GAME.pkg`**.
3. Let the game install.
4. When it is done, open PKG Vault and choose **Delete FULL_GAME.pkg** to free the space.

---

## Good to know

- **Parts can be copied in any order.** The join always puts them in number order.
- **After a part is copied, it is renamed on the USB** to `game.pkg.0.done`, so it is not copied twice. To copy it again, remove the `.done` ending.
- **One USB can hold several parts.** One Copy press copies all of them.
- **Do not mix two games.** The join uses every saved part.
- **Parts are deleted only after a successful join.** If the join fails (for example, the disk is full), your parts are kept.
- **Network upload is built in.** The PS4 app serves a simple upload page on port **8080**. It supports files of any size, either as split parts or as one full PKG. No FTP client is required.
- **USB detection:** the app looks at `/mnt/usb0/` to `/mnt/usb7/`.
- **The app does not install the game by itself.** It prepares `FULL_GAME.pkg`, and you install it with your Package Installer. (An experimental auto-install option exists in the code, but it is turned off.)
- **Log file:** the app writes a small log to `/data/pkg_vault_log.txt` on the PS4. If something goes wrong (for example, a black screen), the first lines of this file help find the problem.

---

## Troubleshooting

| Problem | What to try |
|---------|-------------|
| The PS4 says the PKG is invalid | You installed the **ZIP**. Unzip it and use `final.pkg` inside. |
| "USB: not found" | Plug the USB in again, wait a few seconds, use exFAT. Or use **Web transfer** instead. |
| Web transfer page does not open | Make sure Web transfer is ON in PKG Vault, the PC and PS4 are on the same network, and nothing is using port 8080. Check the PS4 IP in Settings > Network > View Connection Status. |
| Web transfer is slow | Use wired Ethernet or 5 GHz Wi-Fi. The speed limit is usually the network or the PS4 drive, not this app. The split-parts path still uses the Join step and can be slower overall than one full PKG. |
| "No parts found on the USB" | Part names must contain `.pkg.` and end in a number, like `game.pkg.0`. Names ending in `.done` are ignored. |
| "Copy FAILED" | The PS4 drive may be full, or the USB was removed. Free space and try again. |
| "Join FAILED" | Not enough free space. Your parts are kept. Free space and join again. |
| The Package Installer cannot see `FULL_GAME.pkg` | Make sure it can browse `/data/pkg_vault/`. |
| Black screen when the app opens | Check `/data/pkg_vault_log.txt` and open an issue with its first lines. |

---

## Build details (for developers)

- `pkg_vault.c` is the whole PS4 app (menu, controller, copy, join).
- `icon0.png` is the app icon (512×512). The build uses it automatically if it is in the main folder.
- `.github/workflows/build.yml` builds the PKG on GitHub Actions:
  1. downloads the **OpenOrbis PS4 Toolchain v0.5.4** (`toolchain-llvm-18.tar.gz`),
  2. compiles with `clang-18` and links with `lld`,
  3. makes `eboot.bin` with `create-fself`,
  4. makes `param.sfo`, a GP4 file and the fake PKG with the toolchain's `PkgTool.Core`,
  5. uploads `final.pkg` as an artifact.
- To change the **name shown on the PS4**, edit `TITLE` in `build.yml` and `APP_NAME` in `pkg_vault.c`.
- To change the **credits text** inside the app, edit `CREDITS` in `pkg_vault.c`.
- To try the experimental auto-install, set `EXTRA_CFLAGS: "-DENABLE_APPINST"` in `build.yml`. It may not work.

---

## Credits

- **OnyxSoul-1**: idea, design and testing.
- Built with **Claude** (Anthropic) and **DeepSeek**.
- [OpenOrbis PS4 Toolchain](https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain) and LibOrbisPkg tools.

## My try
soo the usb is like bug ineed to fix too i add you can use too things the ps4 xpla... idk the name ok and my app, and you use that app to not my i mean that copy the files and but in the pkg s or v.. is big name not tall only the name app on the ps4 and than you but you go to your own and paste the files one by one and than done and than you join and done game do you know my game ??  ((is Ghost of ...))

## Disclaimer

This is homebrew software, made for **personal use with content you own**. It comes **without any warranty**. You use it at your own risk. This project is not made by or connected to Sony.

See the `LICENSE` file for the license.
