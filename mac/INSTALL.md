# Install ESS Tracker on macOS

**Website:** https://tracker.euclideesolutions.com

You need an **employee account** (username and password) created by your admin.

---

## Before you start

Choose the right download for your Mac:

| Your Mac | Download |
|----------|----------|
| Apple Silicon (M1, M2, M3, M4) | `esstracker-<version>-arm64.dmg` |
| Intel | `esstracker-<version>-x86_64.dmg` |

To check: **Apple menu → About This Mac**. "Chip: Apple M…" means Apple Silicon. "Processor: Intel" means Intel.

---

## Step 1 — Sign in to the website and download

1. Open https://tracker.euclideesolutions.com and sign in.
2. Go to **Download** and select **macOS**.
3. Choose the Apple Silicon or Intel `.dmg` and download it.

![Download page, macOS selected](images/01-download.png)

---

## Step 2 — Install the app

1. Open the downloaded `.dmg` file.
2. Drag **esstracker** into **Applications**.
3. Eject the disk image when finished.

> **Photo to add:** the disk image window with `esstracker` dragged onto the Applications folder.

### First launch

Open **Applications → esstracker**.

If macOS says the app cannot be opened because the developer cannot be verified, **right-click** (or Control-click) **esstracker** in Applications, choose **Open**, then click **Open** again.

---

## Step 3 — Allow screen and window access

Tracking needs two permissions:

1. Open **System Settings → Privacy & Security**.
2. Under **Accessibility**, turn **esstracker** on.
3. Under **Screen Recording**, turn **esstracker** on.
4. Quit esstracker and open it again so the permission takes effect.

> **Photo to add:** Privacy & Security with esstracker turned on under Screen Recording.

---

## Step 4 — Sign in

Use the same **username and password** as the website. The **Server** field is filled in automatically with `https://tracker.euclideesolutions.com`.

![Desktop sign-in window](../shared/images/04-agent-sign-in.png)

Click **Sign in & start tracking**.

---

## Step 5 — Check the menu bar icon

After sign-in, look for the **esstracker** icon in the menu bar at the top of the screen.

> **Photo to add:** the menu bar with the esstracker icon.

---

## Step 6 — Confirm on the website

Your manager opens the dashboard and sees you **online** with activity within a few minutes.

![Manager dashboard](../shared/images/06-manager-dashboard.png)

---

## Troubleshooting

| Problem | What to do |
|---------|------------|
| App cannot be opened (unidentified developer) | Right-click **esstracker** → **Open** → **Open** |
| Window titles or screenshots are blank | Turn on **Accessibility** and **Screen Recording**, then quit and reopen the app |
| Sign-in fails | Check username/password on the website; confirm the server is `https://tracker.euclideesolutions.com` |
| Wrong download (app will not run) | Download the **arm64** file for Apple Silicon, or **x86_64** for Intel |

---

## Uninstall

1. Quit esstracker from the menu bar.
2. Drag **esstracker** from **Applications** to the Trash.
3. Optional: remove it from **System Settings → General → Login Items** if it is listed.
