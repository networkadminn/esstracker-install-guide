# Install ESS Tracker on Windows 10 / 11

**Website:** https://tracker.euclideesolutions.com

You need an **employee account** (username and password) created by your admin.

---

## Step 1 — Sign in to the website and download

1. Open https://tracker.euclideesolutions.com and sign in.
2. Go to **Download** and select **Windows**.
3. Click **Download** for the `esstracker-Setup-<version>.exe` installer.

![Download page, Windows selected](images/01-download.png)

> **Photo to add:** the file in your Downloads folder (`esstracker-Setup-….exe`).

---

## Step 2 — Run the installer

1. Double-click **esstracker-Setup-….exe**.
2. If **Windows protected your PC** appears, click **More info**, then **Run anyway**.
3. Follow the wizard. Keep these options unless IT says otherwise:
   - Start Menu shortcut
   - **Start esstracker automatically when I sign in to Windows**
4. Click **Finish**.

> **Photo to add:** the installer wizard page with the startup checkbox.

---

## Step 3 — Sign in

Open **esstracker** from the Start Menu. The sign-in window opens.

Use the same **username and password** as the website. The **Server** field is filled in automatically with `https://tracker.euclideesolutions.com`.

![Desktop sign-in window](../shared/images/04-agent-sign-in.png)

Click **Sign in & start tracking**.

---

## Step 4 — Check the tray icon

The icon appears in the notification area (bottom-right, near the clock). If you do not see it, click the **^** arrow to show hidden icons.

> **Photo to add:** the taskbar notification area with the esstracker icon.

---

## Step 5 — Confirm on the website

Your manager opens the dashboard and sees you **online** with activity within a few minutes.

![Manager dashboard](../shared/images/06-manager-dashboard.png)

---

## Alternative: ZIP install (only if IT sends a .zip)

1. Extract the **entire** ZIP. It must contain `esstracker-Agent.exe` and the `_internal` folder.
2. Right-click `install.ps1` and choose **Run with PowerShell**, or run in PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Launch
```

---

## Troubleshooting

| Problem | What to do |
|---------|------------|
| SmartScreen blocks the installer | **More info** → **Run anyway** |
| Icon missing from taskbar | Click **^** in the notification area |
| Sign-in fails | Check username/password on the website; confirm the server is `https://tracker.euclideesolutions.com` |
| Not starting at login | Check the Startup folder (`Win + R` → `shell:startup`) for **esstracker** |

---

## Uninstall

**Settings → Apps → Installed apps → esstracker → Uninstall**, or use the uninstall shortcut in the Start Menu.
