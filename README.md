# Kakarot VR

[Русский](README_RU.md) · [Download](https://github.com/HideScar/KakarotVR/releases) · [Report a bug](https://github.com/HideScar/KakarotVR/issues/new/choose) · [Illustrated controls guide](https://hidescar.github.io/KakarotVR/?lang=en)

**Experience DRAGON BALL Z: KAKAROT from a first-person perspective with VR motion controllers.**

Kakarot VR is an unofficial modification built on [UEVR](https://github.com/praydog/UEVR). KAKAROT is an action RPG that follows the Dragon Ball Z story, combining exploration, flight, character progression and fast-paced battles. This mod adapts its gameplay to VR, from exploring the world to performing iconic super attacks with your hands.

## Features

| Feature | What the mod adds |
| --- | --- |
| First-person gameplay | Head-relative movement and flight, smooth turning, tracked hands and character-dependent camera height. |
| Motion-controlled combat | Melee and defensive gestures, head-directed aiming in supported modes, and pose-based controls for supported super attacks. |
| Attack effects | Native Ki charge and Surge auras, plus supported super-attack visual effects positioned for VR. |
| VR-friendly interface | Repositioned HUD, wrist radar, controller button prompts and adapted menus. |
| Exploration and vehicles | VR controls for world exploration, Nimbus and supported vehicles. |
| Story and dialogue | Automatic presentation adjustments for dialogue, cutscenes and video sequences, plus adaptations for some mini-games. |
| Customization | English and Russian settings, adjustable camera and controls, comfort options and individual effect toggles. |

## Download and installation

**[Download Kakarot VR](https://github.com/HideScar/KakarotVR/releases)**

Requirements:
- DRAGON BALL Z: KAKAROT for PC, installed on Windows.
- A PC VR headset and a working OpenXR runtime.
- [UEVR Nightly 01143 (1.05+195-4ee5c6b6)](https://github.com/praydog/UEVR-nightly/releases/tag/nightly-01143-4ee5c6b6162dee2291fc75f9dfc57667f6d45a2d). Other UEVR builds have not been verified.

1. Extract the specified UEVR build to a separate folder.
2. Download the Kakarot VR release ZIP from **Assets** (not GitHub's automatic source archives), extract it and run `Install.cmd` with the game and UEVR closed.
3. Start your VR runtime, KAKAROT and UEVR Injector.
4. Select `AT-Win64-Shipping.exe`, choose OpenXR and click **Inject**. First person starts automatically once gameplay and headset tracking are available.

The installer includes the ready-to-use game-specific profile and default settings. It preserves any existing profile as a backup when you confirm installation. To roll back, close the game and UEVR and run `Restore_previous.cmd`.

Detailed installation, settings, troubleshooting and recovery instructions are included in the archive in both languages.

**UEVR warning:** If the injector detects VR plugins in the game directory, click OK and then No when asked to open that directory. On the tested setup, injection works without modifying those files. If VR initialization fails, refer to the included troubleshooting instructions.

## Settings and controls

Open the UEVR menu using **Insert** or **L3 + R3** with the default bindings, enable **Advanced Mode**, then open **Script UI**. The Kakarot VR menu supports English and Russian. If the HUD is missing, select **Restore game HUD**.

## Beta status and known limitations

The project is in public beta. No critical problems were observed during approximately six hours of development playtesting; this does not establish compatibility with every game sequence, character, DLC or hardware setup.

- Some attack effects or auras may occasionally appear late, be misplaced or fail to display.
- Certain strong hits, scripted sequences or transitions may temporarily switch the camera to third person.
- Frame-rate drops may occur depending on hardware, scene complexity and enabled features.
- Some DLC-specific attacks, mini-games and unusual story situations may still need adjustments.

The primary test setup is Pico 4 Ultra with Virtual Desktop and OpenXR. Full compatibility with other headsets, controllers and game versions is not yet confirmed. If VR causes discomfort, stop playing and adjust or disable the relevant feature.

## Roadmap

- Improve the consistency of supported attack effects and controller interactions.
- Expand DLC support, including additional Bardock-specific attacks.
- Explore adaptation of DRAGON BALL DAIMA content, subject to feasibility.
- Improve documentation and stability based on bug reports.

## Reporting bugs

Please use [GitHub Issues](https://github.com/HideScar/KakarotVR/issues/new/choose). Include your mod and UEVR versions, headset, character/form, and steps to reproduce the issue.

After an issue occurs, close the game and run `Report.cmd` **before launching another session**. It creates a diagnostic ZIP on your desktop; attach it to the issue after reviewing it for private information. Nothing is uploaded automatically. Issues are public.

## Credits and disclaimer

Built on **[UEVR](https://github.com/praydog/UEVR)** by praydog, with architecture and hand-copy code credited to **[SparkingZeroVR](https://github.com/pillowforge/SparkingZeroVR)** by pillowforge. The package includes the relevant third-party license notices.

Kakarot VR is an unofficial fan-made mod and is not affiliated with the game developer or publisher. It requires a separately installed copy of the game; no game executables, extracted game assets, saves or UEVR binaries are distributed.
