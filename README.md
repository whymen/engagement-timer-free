# Engagement Timer Free

**Track your day by engagement. Turn it into a timesheet you can check.**

Start a timer for a client, switch to another job and come back later. Engagement Timer keeps a local record of each switch so you can review your hours before copying them into Excel. No account, online activation or team sync.

[Download the preview](https://github.com/whymen/engagement-timer-free/releases/tag/v3.4.0-preview.2) · [Licence](LICENSE.md) · [For organisations](COMMERCIAL-LICENSE.md) · [Privacy and storage](PRIVACY.md)

## Choose your download

| Edition | How to start | Best for |
| --- | --- | --- |
| [Portable Web · ZIP](https://github.com/whymen/engagement-timer-free/releases/download/v3.4.0-preview.2/Engagement-Timer-Free-3.4.0-Portable-Web-preview-2.zip) | Extract and open **engagement-timer.html** in a recent Edge or Chrome desktop browser. | Trying the timer without installing software |
| [Windows x64 · ZIP · unsigned preview](https://github.com/whymen/engagement-timer-free/releases/download/v3.4.0-preview.2/Engagement-Timer-Free-3.4.0.2-Windows-x64-UNSIGNED-preview.zip) | Extract to a private local folder. Requires Edge WebView2 Runtime and .NET Framework 4.8. | A desktop window, system tray and optional daily backups |

**Windows preview** · The EXE has no publisher signature. Windows or your organisation may block it. Follow device policy and security warnings. Use Portable Web where permitted.

The two ZIPs above are the application downloads. GitHub’s automatically generated source archives contain only this documentation and screenshots. [SHA-256 checksums](https://github.com/whymen/engagement-timer-free/releases/download/v3.4.0-preview.2/SHA256SUMS.txt) verify file integrity.

## A day with the timer

### 1 · Move between engagements

Add an engagement and an optional charge code. Select its tile to start. Selecting another tile switches the timer. If you forgot to switch after a call, use **Switched now** to correct the time. Select **Stop** when you finish.

![Track showing the active engagement and a log of switches for a fictional audit day](screenshots/track.png)

### 2 · Check your timesheet

Open **Timesheet** to compare logged time with rounded hours. Review rounding, breaks, sundry allocation and holiday settings against your own policy before using **Copy for Excel**. This app does not submit hours to your employer.

![Weekly timesheet with hours by client, charge code and day](screenshots/sheet.png)

### 3 · Review where your time went

Open **Insights**, choose a period and select an engagement to explore the time behind it. The examples below use fictional records.

![Personal Insights showing a breakdown of time by engagement](screenshots/insights.png)

## Keep your records safe

- Try the preview with sample data. Keep client information off unapproved devices. Records and backup files are not encrypted by the app.
- **Portable Web** needs the same file location and browser profile to reliably find past data. Save a JSON backup before moving or replacing the HTML, clearing the browser or switching computers.
- **Windows** can keep running in the system tray when the window closes. Select **Quit** in the tray to exit.
- To switch editions, use **Settings & backup → Save backup** and restore the JSON file in the other edition. Back up the destination first. Restoring replaces its current records.

## Free for individuals, including professional work

An auditor can independently choose this timer for paid work. Colleagues can each make that choice. An organisation needs a **one-time commercial licence** to distribute copies internally, centrally deploy the app, mandate its use or make it a standard workflow. The purchase covers the licensed major version indefinitely, including updates released for that version.

[Request an organisational quote](mailto:info@stainertotle.com?subject=Engagement%20Timer%20organisational%20licence) · [Read the full terms](LICENSE.md) · [Third-party notices](THIRD-PARTY-NOTICES.md)

This is a proprietary release repository. Please share the official download link. For support, email info@stainertotle.com with your edition, version and steps to reproduce the issue. Leave out client details and time records.
