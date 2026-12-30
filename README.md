# zplugin-examples

> [!WARNING]
> **This is an independent open-source project — NOT affiliated with Nikon Corporation.**
>
> - 100% original code written by AI agents
> - Uses NO exploits or Nikon code/keys; relies solely on the camera's unprotected service boot mode via CFB/SD card.
> - Provided strictly for educational purposes,
> - This software is provided "AS IS", with NO warranty.
> - Although designed to minimize risk, permanent camera damage ("bricking") is still possible and may void your warranty.

Example plugins for Nikon Z cameras. Install them with the
[ZFlashKit](https://github.com/AnyZcam/ZFlashKit) app: choose the file, click
Install. You can remove a plugin again with Revert.

Each plugin is made for **one camera and one firmware version**. ZFlashKit
checks this before anything is written.

## Plugins

| File | Camera | Firmware | Source |
|---|---|---|---|
| [zr-fenestra-c110.zplugin](plugins/zr-fenestra-c110.zplugin) | ZR | C 1.10 | [Fenestra](https://github.com/WonderLantern/Fenestra) |
| [zf-fenestra-c301.zplugin](plugins/zf-fenestra-c301.zplugin) | Zf | C 3.01 (card in slot 1) | [Fenestra v0.x](https://github.com/WonderLantern/Fenestra) |
| [zf-fenestra-c301-slot2.zplugin](plugins/zf-fenestra-c301-slot2.zplugin) | Zf | C 3.01 (card in slot 2) | [Fenestra v0.x](https://github.com/WonderLantern/Fenestra) |
| [zf-fenestra-c301-loader.zplugin](plugins/zf-fenestra-c301-loader.zplugin) | Zf | C 3.01 (slot 1, full-size SD) | [Fenestra v1.0](https://github.com/ZacharyHu0/Fenestra/tree/v1.0.0-zf-c301) |
| [z6iii-nloader-c200.zplugin](plugins/z6iii-nloader-c200.zplugin) | Z6III | C 2.00 | [NLoader](https://github.com/ShiSheng233/NLoader) |
| [z6iii-z63patch-c201.zplugin](plugins/z6iii-z63patch-c201.zplugin) | Z6III | C 2.01 | [z63patch](https://github.com/RdWing/z63patch) |
| [z8-nfp-c311.zplugin](plugins/z8-nfp-c311.zplugin) | Z8 | C 3.11 | [NikonFirmwarePatch](https://github.com/XinmiaoZhao/NikonFirmwarePatch) |

**Fenestra v1.0 on the Zf (C 3.01)** requires matching card files.
Install `zf-fenestra-c301-loader.zplugin` once, then copy the `FENESTRA/` folder from the
[release ZIP](https://github.com/ZacharyHu0/Fenestra/releases/tag/v1.0.0-zf-c301)
to the root of the full-size SD card (slot 1). Start the camera normally and
look for **Fenestra** and **WonderLantern** in the Setup Menu. The included
`zf-demo.wlm` is optional.

> [!CAUTION]
> **z6iii-z63patch-c201** has never been tried on a real camera, and the people
> who made the original say not to install it on one. It also needs the file
> [Z63ARM.BIN](companions/z6iii-z63patch-c201/Z63ARM.BIN) on the memory card;
> without it the camera works as normal.

How a plugin file is built: [docs/SAPLUGIN-SCHEMA.md](docs/SAPLUGIN-SCHEMA.md).

## License

AGPL-3.0. Each plugin also keeps the license of the project it comes from (see Source above).

The Zf Fenestra v1.0 loader retains its [PolyForm Noncommercial 1.0.0 license](https://github.com/ZacharyHu0/Fenestra/blob/v1.0.0-zf-c301/LICENSE)
with [additional permission for commercial photography](https://github.com/ZacharyHu0/Fenestra/blob/v1.0.0-zf-c301/EXCEPTIONS.md).

> Required Notice: Fenestra (Copyright (c) 2026 Xizhe Wang and the Fenestra contributors). Not affiliated with or endorsed by Nikon or RED.
