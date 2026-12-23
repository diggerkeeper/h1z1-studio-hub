<p align="center"><img src="docs/images/hero.webp" alt="H1Z1 Studio Hub" width="100%"></p>

<p align="center"><b>English</b> &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="README.fr.md">Français</a></p>

<h2 align="center">One installer for Studio and the server</h2>

<p align="center">Hub installs H1Z1 Asset Studio and the Cranberry Local test server, keeps them up to date and starts the game.</p>

<p align="center"><a href="../../releases/latest"><b>Download Hub</b></a> &nbsp; / &nbsp; <a href="https://github.com/diggerkeeper/h1z1-asset-studio-releases">Asset Studio</a> &nbsp; / &nbsp; <a href="https://github.com/diggerkeeper/cranberry-skin-test-server">Cranberry Local</a></p>

## Install

1. Download `H1Z1StudioHub-<version>.exe` from [the latest release](../../releases/latest) and run it.
2. Choose a folder and press **Install**.
3. Press **Play**. The first time, the Cranberry launcher downloads the game itself (about 14.6 GB).

## What it takes care of

| | |
| --- | --- |
| **[Asset Studio](https://github.com/diggerkeeper/h1z1-asset-studio-releases)** | Make skins, try them on a survivor and put them in the game. |
| **[Cranberry Local](https://github.com/diggerkeeper/cranberry-skin-test-server)** | The server on your own PC where you wear them. |
| **Updates** | Hub checks for new versions when it opens, for both programs and for itself. Turn automatic updates off if you prefer to press the button. |

## Antivirus warnings

Hub is a single unsigned EXE, which some antivirus programs flag. Compare its checksum with the `.sha256` file beside it before you run it:

```powershell
Get-FileHash -Algorithm SHA256 .\H1Z1StudioHub-*.exe
```

Hub is an independent community project, not affiliated with the owners of H1Z1.
