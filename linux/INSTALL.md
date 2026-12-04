# Install ESS Tracker on Ubuntu (Linux)

**Website:** https://tracker.euclideesolutions.com

You need an **employee account** (username and password) created by your admin.

---

## Before you start

| Check | How |
|-------|-----|
| Ubuntu version | Run `lsb_release -rs` (22.04 or 24.04 recommended) |
| Session type | X11 gives the most reliable window titles; Wayland works with permissions |

---

## Step 1 — Sign in to the website and download

1. Open https://tracker.euclideesolutions.com and sign in.
2. Go to **Download** and select **Linux**.
3. Choose your Ubuntu version and click **Download**.

![Download page, Linux selected](images/01-download.png)

The file is named like `esstracker_<version>_ubuntu22.04_amd64.deb` (or `ubuntu24.04`).

---

## Step 2 — Install the package

Open a terminal in the folder where the `.deb` was saved (usually `Downloads`):

```bash
cd ~/Downloads
sudo apt install ./esstracker_*_ubuntu*.deb
```

If apt reports missing dependencies, run:

```bash
sudo apt install -f
```

> **Photo to add:** terminal showing the `apt install` finishing with `Setting up esstracker`.

---

## Step 3 — Start the app and sign in

Start the app with:

```bash
esstracker-agent
```

Or search for **esstracker** in the application menu.

The sign-in window opens. Use the same **username and password** you use on the website. The **Server** field is filled in automatically with `https://tracker.euclideesolutions.com`.

![Desktop sign-in window](../shared/images/04-agent-sign-in.png)

Click **Sign in & start tracking**.

---

## Step 4 — Check the tray icon

After sign-in the app runs in the background. Look for the **esstracker** icon in the top bar.

- On **GNOME (default Ubuntu desktop)** the icon needs the AppIndicator extension. The package recommends it. If the icon is missing, install it:

  ```bash
  sudo apt install gnome-shell-extension-appindicator
  ```

  Then log out and back in.

> **Photo to add:** the tray icon in the top bar.

---

## Step 5 — Confirm on the website

Your manager opens the dashboard and sees you **online** with activity within a few minutes.

![Manager dashboard](../shared/images/06-manager-dashboard.png)

---

## Troubleshooting

| Problem | What to do |
|---------|------------|
| `Unable to locate package` or missing dependencies | Run `sudo apt install -f` |
| No tray icon on GNOME | Install `gnome-shell-extension-appindicator`, log out and in |
| Sign-in fails | Check username/password on the website; check the server URL is exactly `https://tracker.euclideesolutions.com` |
| Window titles are empty (Wayland) | Log out, choose **Ubuntu on Xorg** at the login screen, then start the app again |
| App does not start after reboot | The package sets up autostart; check the app is listed under startup applications |

---

## Uninstall

```bash
sudo apt remove esstracker
```

For IT: config is stored in `~/.config/esstracker/`.
