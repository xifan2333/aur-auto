<!-- 该文件由 scripts/build-readme.sh 自动生成，请勿手动编辑。 -->

# aur-auto

[![AUR 维护者](https://img.shields.io/badge/AUR-xifan-1793D1?logo=arch-linux&logoColor=white)](https://aur.archlinux.org/packages?SeB=m&K=xifan)

使用 GitHub Actions 自动维护 Arch User Repository 软件包的工具集。

## 项目概览
- 每个包通过 `pkgs/<pkgname>/upstream.sh` 钩子检测上游新版本。
- 自动更新 PKGBUILD 元数据，在 clean chroot 中构建并推送至 AUR。

## 维护者
- xifan `<xifan2333@gmail.com>`

## 软件包
| Package | Description | Upstream | Version | Build Status |
| --- | --- | --- | --- | --- |
| `awesun-bin` | AweSun remote control client for Linux (Unofficial Community Package) | `awesun` | 16.5.0.30560 | [![Build Status](https://img.shields.io/github/actions/workflow/status/xifan2333/aur-auto/build-and-publish.yml?branch=main&logo=github&label=build)](https://github.com/xifan2333/aur-auto/actions/workflows/build-and-publish.yml) |
| `dmnotifier-bin` | Cross-platform live-stream danmaku notifier client based on UniBarrage | `dmnotifier` | 1.5.0 | [![Build Status](https://img.shields.io/github/actions/workflow/status/xifan2333/aur-auto/build-and-publish.yml?branch=main&logo=github&label=build)](https://github.com/xifan2333/aur-auto/actions/workflows/build-and-publish.yml) |
| `fcitx5-vinput-bin` | Offline voice input addon for Fcitx5 with optional OpenAI-compatible postprocess | `fcitx5-vinput` | 3.0.1 | [![Build Status](https://img.shields.io/github/actions/workflow/status/xifan2333/aur-auto/build-and-publish.yml?branch=main&logo=github&label=build)](https://github.com/xifan2333/aur-auto/actions/workflows/build-and-publish.yml) |
| `fcitx5-vinput-lite-bin` | Voice input addon for Fcitx5, built without local ASR (binary release) | `fcitx5-vinput-lite` | 3.0.1 | [![Build Status](https://img.shields.io/github/actions/workflow/status/xifan2333/aur-auto/build-and-publish.yml?branch=main&logo=github&label=build)](https://github.com/xifan2333/aur-auto/actions/workflows/build-and-publish.yml) |
| `ftty-bin` | Ultra-lightweight minimalist Wayland terminal emulator with native Kitty graphics protocol | `ftty` | 0.5.0 | [![Build Status](https://img.shields.io/github/actions/workflow/status/xifan2333/aur-auto/build-and-publish.yml?branch=main&logo=github&label=build)](https://github.com/xifan2333/aur-auto/actions/workflows/build-and-publish.yml) |
| `hapi-git` | App for agentic coding - access coding agent anywhere (Built from source) | `hapi-git` | 0.37.3 | [![Build Status](https://img.shields.io/github/actions/workflow/status/xifan2333/aur-auto/build-and-publish.yml?branch=main&logo=github&label=build)](https://github.com/xifan2333/aur-auto/actions/workflows/build-and-publish.yml) |
| `herdr-corral-bin` | VS Code-style terminal workbench plugin for Herdr (Explorer / SCM / GitHub) | `herdr-corral` | 0.1.11 | [![Build Status](https://img.shields.io/github/actions/workflow/status/xifan2333/aur-auto/build-and-publish.yml?branch=main&logo=github&label=build)](https://github.com/xifan2333/aur-auto/actions/workflows/build-and-publish.yml) |
| `ibus-vinput-bin` | Offline and cloud voice input for IBus with optional OpenAI-compatible postprocess (binary release) | `ibus-vinput` | 3.0.1 | [![Build Status](https://img.shields.io/github/actions/workflow/status/xifan2333/aur-auto/build-and-publish.yml?branch=main&logo=github&label=build)](https://github.com/xifan2333/aur-auto/actions/workflows/build-and-publish.yml) |
| `ibus-vinput-lite-bin` | Cloud voice input for IBus, built without local ASR (binary release) | `ibus-vinput-lite` | 3.0.1 | [![Build Status](https://img.shields.io/github/actions/workflow/status/xifan2333/aur-auto/build-and-publish.yml?branch=main&logo=github&label=build)](https://github.com/xifan2333/aur-auto/actions/workflows/build-and-publish.yml) |
| `kdenlive-appimage-pure` | A non-linear video editor for Linux using the MLT video framework (AppImage build) | `kdenlive` | 26.12.0 | [![Build Status](https://img.shields.io/github/actions/workflow/status/xifan2333/aur-auto/build-and-publish.yml?branch=main&logo=github&label=build)](https://github.com/xifan2333/aur-auto/actions/workflows/build-and-publish.yml) |
| `kiro-account-manager-bin` | Kiro IDE account manager - multi-account switching and quota monitoring (Unofficial Community Package) | `kiro-account-manager` | 1.9.3 | [![Build Status](https://img.shields.io/github/actions/workflow/status/xifan2333/aur-auto/build-and-publish.yml?branch=main&logo=github&label=build)](https://github.com/xifan2333/aur-auto/actions/workflows/build-and-publish.yml) |
| `paddy-bin` | A River 0.4+ dynamic tiling Wayland window manager written in Zig with shell-scriptable layouts | `paddy` | 0.1.3 | [![Build Status](https://img.shields.io/github/actions/workflow/status/xifan2333/aur-auto/build-and-publish.yml?branch=main&logo=github&label=build)](https://github.com/xifan2333/aur-auto/actions/workflows/build-and-publish.yml) |
| `river-git-bin` | Non-monolithic Wayland compositor with ext-workspace support (unofficial River development binary) | `river` | 0.6.0dev.r1819.g1f036898f232 | [![Build Status](https://img.shields.io/github/actions/workflow/status/xifan2333/aur-auto/build-and-publish.yml?branch=main&logo=github&label=build)](https://github.com/xifan2333/aur-auto/actions/workflows/build-and-publish.yml) |
| `roxybrowser-bin` | Premier Antidetect Browser - Streamline Your Workflow Effortlessly (Unofficial Community Package) | `roxybrowser` | 4.1.5 | [![Build Status](https://img.shields.io/github/actions/workflow/status/xifan2333/aur-auto/build-and-publish.yml?branch=main&logo=github&label=build)](https://github.com/xifan2333/aur-auto/actions/workflows/build-and-publish.yml) |
| `unibarrage-bin` | High-performance real-time proxy tool to unify live barrage data collection across multiple streaming platforms | `unibarrage` | 1.1.1 | [![Build Status](https://img.shields.io/github/actions/workflow/status/xifan2333/aur-auto/build-and-publish.yml?branch=main&logo=github&label=build)](https://github.com/xifan2333/aur-auto/actions/workflows/build-and-publish.yml) |
| `vremote-bin` | Linux voice remote daemon, PipeWire virtual microphone, CLI and GUI | `vremote` | 0.1.0 | [![Build Status](https://img.shields.io/github/actions/workflow/status/xifan2333/aur-auto/build-and-publish.yml?branch=main&logo=github&label=build)](https://github.com/xifan2333/aur-auto/actions/workflows/build-and-publish.yml) |
| `wayhud-bin` | Universal modern suckless Wayland on-screen HUD (GTK CSS styled) | `wayhud` | 0.1.3 | [![Build Status](https://img.shields.io/github/actions/workflow/status/xifan2333/aur-auto/build-and-publish.yml?branch=main&logo=github&label=build)](https://github.com/xifan2333/aur-auto/actions/workflows/build-and-publish.yml) |
| `wlrec-bin` | Zero-copy Wayland screen recorder with camera and cursor trajectory sidecar | `wlrec` | 0.2.0 | [![Build Status](https://img.shields.io/github/actions/workflow/status/xifan2333/aur-auto/build-and-publish.yml?branch=main&logo=github&label=build)](https://github.com/xifan2333/aur-auto/actions/workflows/build-and-publish.yml) |
| `xrwm-bin` | A River 0.4 Wayland window manager inspired by river-classic with composable shell CLI configuration | `xrwm` | 0.1.13 | [![Build Status](https://img.shields.io/github/actions/workflow/status/xifan2333/aur-auto/build-and-publish.yml?branch=main&logo=github&label=build)](https://github.com/xifan2333/aur-auto/actions/workflows/build-and-publish.yml) |

文档或元数据更新后，请运行 `scripts/build-readme.sh` 重新生成 README。
