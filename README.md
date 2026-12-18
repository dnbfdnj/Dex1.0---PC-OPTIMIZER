# 🖥️ Dex 1.0 Optimizer — How to Use It

**What it is:** A small one-click program that cleans up your PC and makes it run smoother.

---

## 📥 Step 1 — Get the file

Get **`Dex 1.0 Optimizer.exe`** from the `dist` folder of this repository (or from Releases), or ask me for it.

- It is one single file.
- You do not need to install anything else.
- You do not need Python.

## 💾 Step 2 — Save it to your PC

Save the file anywhere easy, like your **Desktop**.

> 📦 If it comes in a `.zip` folder, right-click it and choose **Extract All**.

## ▶️ Step 3 — Run it as administrator

1. Right-click **`Dex 1.0 Optimizer.exe`**.
2. Click **Run as administrator**.
3. Click **Yes** on the window that pops up.

> 💡 **Why?** Some fixes (like GPU settings and system registry tweaks) need administrator access. Running as administrator makes sure all of them work.

> 🪟 **Windows 11 tip:** The option may be under **Show more options** first, then **Run as administrator**.

The first start takes a few seconds. Please wait.

## 🔒 Step 4 — Windows may show a warning

Windows might say **"Windows protected your PC"**.

1. Click **More info**.
2. Click **Run anyway**.

> ✅ **Why is this safe?**
> - It is not a virus.
> - It is the program you asked for.
> - This warning shows for any new program Windows has not seen before.
> - The code is in this repository — you can see exactly what it does.

> 🛡️ **If Windows blocks the file (Smart App Control):** Some Windows 11 PCs block new unsigned apps with the message *"An Application Control policy has blocked this file"*. There is no "Run anyway" for this. You have two choices:
> - Start the app from the Python files instead: install Python, then open `Dex1.0\Dex1.0.pyw`.
> - Or turn off **Smart App Control** in **Windows Security → App & browser control**. This is one-way: you cannot turn it back on without reinstalling Windows.

## 🔄 Step 5 — Create a backup first (recommended)

Before doing anything, open the **Tweaks** page and click **CREATE RESTORE POINT** under **Backup**.

- This lets you undo changes later if you want.
- You can skip this, but it is safer to do it.
- Windows allows one restore point per day.

## ⚙️ Step 6 — Use the app

| Page | What to do |
| --- | --- |
| 🏠 **Home** | Click the big **OPTIMIZE NOW** button. It runs the selected fixes in one click. Leave only the ones you want turned ON. |
| 🎮 **GPU** | Click **APPLY AMD SETTINGS** or **APPLY NVIDIA SETTINGS** to set your gaming settings. It detects your graphics card automatically. On AMD cards, the **Quick switches** turn **AMD FreeSync** or **Radeon Anti-Lag** on or off. |
| 🧩 **Essentials** | Pick one-time tweaks with the checkboxes, then click **RUN SELECTED**. |
| 🛠️ **Tweaks** | Turn individual tweaks on or off with the switches. Turn off any tweak you do not want. |

## ⏳ Step 7 — Wait for it to finish

- Do not close the window while it is working.
- The program tells you when it is done.
- Reopen your game (and AMD Software if you use AMD) so new settings take effect.

## ↩️ Step 8 — Undo if you want

- **Tweaks page:** click **RESTORE ALL** to undo the three registry tweaks. Each Windows setting (Game Mode, Windowed Games, HAGS, Core Isolation, Video glitch fix) has its own switch — turn it off there.
- **GPU page:** click **RESTORE AMD PREFS** to put back the AMD Software preference values saved before applying. The Quick switches (FreeSync, Anti-Lag) keep their own state.
- **Home page:** click **Restore Balanced plan** to go back to the default power plan. **RESET ALL** only resets the ticked task list.

## ⚠️ Good to know

| Topic | What to know |
| --- | --- |
| **NVIDIA settings** | Some (like DSR Factors) are not supported automatically. The app shows them as "not supported". |
| **AMD settings** | Texture Filtering Quality needs administrator rights. Run the app as administrator. |
| **Per-game AMD options** | Eyefinity, custom color, etc. are not set. They stay on global defaults. |
| **Video glitches** | If videos or Discord screen share stutter or repeat frames, turn off **AMD FreeSync** or **Radeon Anti-Lag** in the GPU page Quick switches. Also try **Video glitch fix (MPO off)** under Tweaks → Windows & gaming settings. It needs administrator rights and a Windows restart. |
| **One PC only** | Only run it on your own PC. Check what each tweak does before turning it on. |

---

## 🎉 That's it!

**Right-click → Run as administrator → Create Restore Point → Click Optimize → Done.**
