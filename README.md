# Simple Minecraft-like Voxel Game (Ursina)

This is a minimal starter project that creates a small voxel-based world in Python using the Ursina engine. You can walk around (first-person), destroy blocks with left-click, and place blocks with right-click.

## Requirements

- Python 3.8+
- pip

## Install

Create a virtual environment (recommended) and install dependencies:

```bash
python -m venv venv
# On macOS / Linux
source venv/bin/activate
# On Windows (PowerShell)
venv\Scripts\Activate.ps1

pip install -r requirements.txt
```

Note: Ursina may install additional dependencies (panda3d or pyglet backend) automatically. If you run into issues, consult the Ursina docs: https://www.ursinaengine.org/

## Run

```bash
python main.py
```

## Controls

- WASD: move
- Mouse: look
- Space: jump
- Left mouse: destroy block under cursor
- Right mouse: place block adjacent to the block under cursor

## Ideas to extend

- Use Perlin/simplex noise to generate larger procedural terrain
- Add textures instead of solid colors (provide images in an `assets/` folder)
- Save/load world to disk
- Add inventory / block types UI
- Improve performance using greedy meshing or chunking (many blocks in the scene will slow down rendering)

If you want a version with Pygame, Panda3D, or without any external engines, or you want help adding textures / saving / chunking, tell me which direction and I’ll provide the next steps.
