# ToonShaderGraph

A Unity URP Toon Shader demo built with Shader Graph (`Assets/ToonShader.shadergraph`).

## Requirements

- **Unity**: `2022.3.62f3` (URP `14.0.12`)
- **Required Package**: `com.unity.inputsystem` (Input System enabled in `ProjectSettings`)

## Project Structure

- `Assets/ToonShader.shadergraph` — Toon shader implemented in Shader Graph
- `Assets/Scenes/SampleScene.unity` — Main demo scene
- `Assets/Materials/` — Sample materials (`ToonHuman`, `ToonShader`, `ToonCube`, `Palen`)
- `Assets/Scripts/`
  - `FreeFlyCamera.cs` — Free-fly camera controller using `UnityEngine.InputSystem`
  - `LightFunction.cs` — Toggles light orientation between a fixed angle and following the main camera
  - `UI_Animator.cs` — Drives UI panel show/hide animations on pointer enter/exit
- `Assets/Animation/` — Character idle and UI panel animation controllers/clips

## FreeFlyCamera Controls

- **Toggle Free Camera**: `ESC` (locks/unlocks cursor)
- **Move**: `W` / `A` / `S` / `D` or Arrow keys
- **Up / Down**: `Left Ctrl` / `C`
- **Look**: Mouse movement
- **Boost Speed**: Hold `Left Shift` (adjust boost speed with **Mouse Scroll Wheel**)

## Character Model

The character model is hosted on Google Drive:
[Charactor Model](https://drive.google.com/drive/folders/13N9MHVC4QH2NaS6MKWR1070YDpJc5lsD?usp=sharing)
