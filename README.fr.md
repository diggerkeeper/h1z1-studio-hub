<p align="center"><img src="docs/images/hero.webp" alt="H1Z1 Studio Hub" width="100%"></p>

<p align="center"><a href="README.md">English</a> &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <b>Français</b></p>

<h2 align="center">Un seul programme pour installer Studio et le serveur</h2>

<p align="center">Hub installe H1Z1 Asset Studio et le serveur de test Cranberry Local, les tient à jour et lance le jeu.</p>

<p align="center"><a href="../../releases/latest"><b>Télécharger Hub</b></a> &nbsp; / &nbsp; <a href="https://github.com/diggerkeeper/h1z1-asset-studio-releases/blob/main/README.fr.md">Asset Studio</a> &nbsp; / &nbsp; <a href="https://github.com/diggerkeeper/cranberry-skin-test-server/blob/main/README.fr.md">Cranberry Local</a></p>

## Installation

1. Téléchargez `H1Z1StudioHub-<version>.exe` dans [la dernière version](../../releases/latest) et lancez-le.
2. Choisissez un dossier et cliquez sur **Installer**.
3. Cliquez sur **Jouer**. La première fois, le lanceur Cranberry télécharge le jeu (environ 14,6 Go).

## Ce qu’il gère

| | |
| --- | --- |
| **[Asset Studio](https://github.com/diggerkeeper/h1z1-asset-studio-releases/blob/main/README.fr.md)** | Créer des apparences, les essayer sur un survivant et les mettre dans le jeu. |
| **[Cranberry Local](https://github.com/diggerkeeper/cranberry-skin-test-server/blob/main/README.fr.md)** | Le serveur sur votre propre PC, où vous les portez. |
| **Mises à jour** | À chaque ouverture, Hub cherche les nouvelles versions des deux programmes et la sienne. Vous pouvez désactiver la mise à jour automatique. |

## Alertes antivirus

Hub est un EXE unique non signé, que certains antivirus signalent. Comparez sa somme de contrôle au fichier `.sha256` associé avant de le lancer :

```powershell
Get-FileHash -Algorithm SHA256 .\H1Z1StudioHub-*.exe
```

Hub est un projet communautaire indépendant, sans lien avec les propriétaires de H1Z1.
