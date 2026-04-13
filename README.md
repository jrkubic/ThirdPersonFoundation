# ThirdPersonFoundation

A minimal Godot 4.6 foundation for third-person games. Starting point for any future third-person project — a working player controller, camera, menu, and level wired together with nothing extra.

![Menu screen](images/menuScreenPic.png)
![Default player](images/defaultPlayerPic.png)

## What's included

### Player controller — `scripts/player.gd`
A `CharacterBody3D` with:
- WASD movement relative to camera yaw
- Mouse-look (yaw on the body, pitch on the SpringArm, clamped)
- Space to jump, Escape to toggle mouse capture
- Gravity, ground friction, and reduced air control
- Uses the engine's built-in `velocity` and `move_and_slide()` — no Godot 3 leftovers

### Player scene — `scenes/player.tscn`
Instanceable player rig:
- `CharacterBody3D` root with capsule `CollisionShape3D`
- `Skin` capsule mesh (placeholder body)
- `SpringArm3D` mounted at head height with `Camera3D` child — automatically pulls in when it hits geometry

### World scene — `scenes/world.tscn`
A blank level to drop the player into:
- `WorldEnvironment` with procedural sky
- `DirectionalLight3D` with shadows
- 60×60 ground `StaticBody3D`
- Instanced `Player` spawned above the ground

### Menu — `scenes/menu.tscn` + `scripts/menu.gd`
Title screen that's the game's main scene:
- **Start Game** → loads `scenes/world.tscn`
- **Quit** → exits
- Releases mouse capture on load so buttons are clickable

### Input map (`project.godot`)
- `move_forward` / `move_back` / `move_left` / `move_right` — WASD
- `jump` — Space
- `toggle_mouse_captured` — Escape
- `look_up` / `look_down` / `look_left` / `look_right` — declared for future gamepad bindings

## Using this as a starting point

1. Clone, open in Godot 4.6, press F5 — the menu loads, Start Game drops you into the world.
2. Replace the capsule `Skin` mesh with a real character model.
3. Build your level by editing `scenes/world.tscn` (or swap it via `game_scene` on the menu).
4. Extend `player.gd` with whatever the game needs — sprint, crouch, interact, etc.

## Requirements

- Godot 4.6 (Forward+ renderer)
- Uses Jolt Physics (configured in `project.godot`)
