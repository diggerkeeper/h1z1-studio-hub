<p align="center"><img src="docs/images/hero.webp" alt="H1Z1 Studio Hub" width="100%"></p>

<p align="center"><a href="README.md">English</a> &nbsp;·&nbsp; <b>简体中文</b> &nbsp;·&nbsp; <a href="README.fr.md">Français</a></p>

<h2 align="center">Studio 和服务器，一个程序装好</h2>

<p align="center">Hub 负责安装 H1Z1 Asset Studio 和 Cranberry Local 测试服务器，保持更新，并启动游戏。</p>

<p align="center"><a href="../../releases/latest"><b>下载 Hub</b></a> &nbsp; / &nbsp; <a href="https://github.com/diggerkeeper/h1z1-asset-studio-releases/blob/main/README.zh-CN.md">Asset Studio</a> &nbsp; / &nbsp; <a href="https://github.com/diggerkeeper/cranberry-skin-test-server/blob/main/README.zh-CN.md">Cranberry Local</a></p>

## 安装

1. 在 [最新版本](../../releases/latest) 下载 `H1Z1StudioHub-<版本>.exe` 并运行。
2. 选一个安装位置，点 **安装**。
3. 点 **开始游戏**。第一次会由 Cranberry 启动器下载游戏本体（约 14.6 GB）。

## 它管什么

| | |
| --- | --- |
| **[Asset Studio](https://github.com/diggerkeeper/h1z1-asset-studio-releases/blob/main/README.zh-CN.md)** | 做皮肤、给人物试穿、放进游戏。 |
| **[Cranberry Local](https://github.com/diggerkeeper/cranberry-skin-test-server/blob/main/README.zh-CN.md)** | 跑在你自己电脑上的服务器，进去穿上皮肤。 |
| **更新** | 每次打开都会检查两个程序和 Hub 自己的新版本。不想自动更新可以关掉，改为手动点。 |

## 杀毒软件提示

Hub 是没有数字签名的单文件程序，个别杀毒软件可能误报。运行前可以和旁边的 `.sha256` 文件核对校验值：

```powershell
Get-FileHash -Algorithm SHA256 .\H1Z1StudioHub-*.exe
```

Hub 是独立的社区项目，与 H1Z1 的权利人没有关联。
