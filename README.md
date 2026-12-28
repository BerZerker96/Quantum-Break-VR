
<img width="1344" height="756" alt="Gemini_Generated_Image_dc0dac17da885b2a" src="https://github.com/user-attachments/assets/dfdaf4c0-1577-4146-9033-7baa8d11ce6c" />


# ⏱️ QUANTUM BREAK VR

**Play Quantum Break on PC in VR, with any OpenXR headset**

![version](https://img.shields.io/badge/version-0.9.4--alpha-FCC400) ![game](https://img.shields.io/badge/DirectX-11-1a1d22) ![xr](https://img.shields.io/badge/OpenXR-any%20headset-657D82)

[Install](#-install) • [Features](#-features) • [Controls](#-controls) • [Help](#-help) • [Credits](#-credits)
⚠️tested on latest steam dx11 version⚠️


<img width="4916" height="2630" alt="qqq" src="https://github.com/user-attachments/assets/5c0ed384-3781-45dc-8906-297552c2dcfc" />




</div>

---

## 📦 Install

| Step | What to do |
| :---: | --- |
| **1** | Open the game folder, the one with `QuantumBreak.exe`<br>Steam: `...\steamapps\common\QuantumBreak\dx11` |
| **2** | Copy **`dxgi.dll`** and **`qbvr_config.txt`** from the `mod` folder into it |
| **3** | Start your VR software (SteamVR, Virtual Desktop, Meta, Pimax Play ...) |
| **4** | Start the game as usual |
| **5** | Press **Insert**, or hold **L3 + R3**, to open the VR panel |

It works from the first launch. The first start can take a few seconds longer.

> ⚠️ **Use QBVR alone.** Remove other camera, VR, ReShade and 3DMigoto files from the game folder first
> (`d3dx.ini`, `nvapi64.dll`, `d3d11.dll`, `ShaderFixes`).

| | |
| --- | --- |
| 🔄 **Update** | Replace `dxgi.dll`. Keep your own `qbvr_config.txt`. |
| 🔀 **`dxgi.dll` already in use?** | Use `version.dll` from the `alternative` folder instead. Never use both. |
| 🗑️ **Uninstall** | Delete `dxgi.dll` (or `version.dll`), `qbvr_config.txt` and the `QBVR` folder. |

---

## ✨ Features

| | Feature | What you get |
| :---: | --- | --- |
| 🥽 | **Real 3D** | Head and position tracking, in gameplay and cutscenes |
| 📐 | **Fits your headset** | Its own resolution, shape and field of view, set automatically |
| 🎯 | **Head aim** | Crosshair, hands and weapon follow your head; the world stays still |
| 👁️ | **First person** | See through Jack's eyes |
| 🖥️ | **Flat screen** | Pause menus and video episodes on a virtual screen |
| 🧭 | **HUD** | Size, depth and height are adjustable |
| 🎨 | **Clean picture** | No depth of field, motion blur or black bars; light FXAA |
| 🛋️ | **Comfort** | Level horizon, less camera shake, recenter at any time |
| 🚀 | **Performance** | Runs at your headset's refresh rate; optional foveated rendering (NVIDIA GTX 16 / RTX 20 or newer) |
| 🎛️ | **VR panel** | Change everything in the headset with gamepad, keyboard or mouse |

### 3D modes

Press **F8** to switch.

| Mode | How it works | GPU cost |
| --- | --- | :---: |
| ⭐ **Native stereo** (default) | The game draws both eyes every frame | High |
| ⚡ **Stereo Rebuild** | One eye is drawn, the other is rebuilt from it | Low |
| 🔁 **Alternate eye** | The eyes take turns, one per frame | Low |
| 👤 **Head-tracked mono** | One picture for both eyes, no 3D | Low |
| 🖥️ **Flat screen** | The game on a virtual screen | Low |

---

## 🎮 Controls

| Key | Action |
| :---: | --- |
| **Insert** or hold **L3 + R3** | VR panel |
| **Space** or **F9** | Recenter |
| **F8** | Next 3D mode |
| **F6** | Flat screen on / off |
| **F7** | HUD on / off |
| **End** | First person on / off |
| **Delete** | Screenshot |

You can change all of them in the panel's **Hotkeys** tab.

---

## 🔧 Help

| Problem | Try this |
| --- | --- |
| **VR does not start** | Start your VR software before the game |
| **`version.dll` does nothing** | Use `dxgi.dll` instead |
| **Frame rate too low** | Switch to Stereo Rebuild (**F8**), or lower *VR resolution* in the View tab |
| **Textures or shadows look poor** | Raise them in the game's own graphics menu |
| **Something else** | Search `QBVR\qbvr.log` for `SETUP`: it lists known problems on your PC |

**🐞 Report a bug:** VR panel → **View** → **Make a report folder**, then zip that folder and send it.

---

## 💛 Credits

| | Who | For |
| :---: | --- | --- |
| 🧱 | **mark-mon** | The VR framework (XrBridge, vrkit) and GOTGVR, which this mod is built on |
| 🧭 | **Quantum Break 6DOF** head tracking mod | Used as a guide |
| 🌫️ | **3DMigoto** motion blur / depth of field disabler | Used as a guide |
| 🧰 | **Dear ImGui**, **MinHook**, **OpenXR SDK**, **NVIDIA NVAPI** | Open-source libraries and headers |

---

<div align="center">

🛠️ **For modders:** [NOTES.md](NOTES.md) • [EXE_REPORT.md](EXE_REPORT.md) • [CHANGELOG.md](CHANGELOG.md)

</div>
