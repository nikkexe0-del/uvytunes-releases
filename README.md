# uvytunes for Windows

A music player for Windows 10 and 11, by **Nikshep Doggalli (nikk.exe)**.

**[Download the installer](https://github.com/nikkexe0-del/uvytunes-releases/releases/latest/download/uvytunes-setup.exe)** · [Website](https://uvytunes-windows.pages.dev) · [Privacy](https://uvytunes-windows.pages.dev/privacy)

This repository holds the installers and nothing else. The app also looks here for new versions.

## Installing

Open `uvytunes-setup.exe`. It goes into your own user folder and needs no administrator rights.

Windows may show "Windows protected your PC", because the installer has no paid code-signing certificate yet. To check the file first, compare its SHA-256 with `SHA256SUMS.txt` in the same release:

```powershell
Get-FileHash .\uvytunes-setup.exe
```

Then choose **More info**, **Run anyway**.

## Access key

The app opens with an account and an access key from nikk.exe. One key is for one person on one PC. Plus and Pro keys unlock those plans. [Get a key](https://uvytunes-windows.pages.dev/#plans).

## Updates

uvytunes fetches new versions by itself and installs one when you choose **Update and restart**. Every update is checked against a signature before it runs. Version 0.1.0 cannot update itself: install the newest version over it once.

## Terms

uvytunes is free to install, needs an access key to open, and is not open source. See [LICENSE](LICENSE).

[nikkftw.cyou](https://nikkftw.cyou) · [GitHub](https://github.com/nikkexe0-del)
