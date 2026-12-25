# Glass for atomd

[简体中文](README.zh-CN.md)

Translucent glass: the window shows through the sidebar, with soft cards and system blue.

![Glass, light](previews/light.png)

![Glass, dark](previews/dark.png)

## Install

In atomd, open **Settings → Community plugins**, find **Glass theme** and choose **Install**. Then pick **Glass** under **Settings → Appearance → Theme**. It follows the system's light and dark mode.

A theme only changes colours and the window frame (sidebar, tab bar, page cards). It runs no code and asks for no permissions.

## Manual installation

1. Download `plugin.nshpkg` from [Releases](https://github.com/ryzencool/atomd-theme-glass/releases/latest).
2. In **Settings → Community plugins**, turn on **Developer mode** and install the file.

## Make your own

Copy this repository, change `themes/glass.json` (the keys are in the [theming guide](https://atomd.ai/docs/dev/theming)), and give the plugin its own `id` in `manifest.json` and `nsh.json`.

## License

MIT
