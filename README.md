# Cozyville Map Maker

A lightweight, high-performance 2D tile-based map editor built with C++ and Win32 API. Designed specifically for pixel art games, Cozyville Map Maker allows you to slice spritesheets, layer your worlds, and export them directly into game-ready formats.

##  Features

- **Layered Editing**: Three distinct layers (Ground, Objects, Overlays) for complex depth.
- **Smart Slicing**: Automatically slices PNG spritesheets into 16x16 tiles.
- **Dynamic Map Size**: Resize your world on the fly.
- **Optimized Export**: 
    - Exports only the tiles actually used in your map to save space.
    - Generates separate `.txt` data files for each layer.
    - Produces a full `full_map_preview.png` for quick reference.
    
- **Intuitive Controls**:
    - `Left Click`: Place Tile
    - `Right Click`: Erase Tile
    - `Middle Click + Drag`: Pan Camera
    - `Ctrl + Scroll`: Zoom In/Out
    - `Layer Switch`: Via the Menu Bar

### Assets Structure
Place your tilesets in the following folders:
- `/landtiles`: Ground layer tiles.
- `/objects`: Middle layer objects (trees, fences, etc.).
- `/overlays`: Top layer effects or transparency details.

## 📂 Export Format

The "Export" command generates a `maps/` folder containing:
1. **Tiles**: Individual PNGs of used sprites.
2. **Data**: `map01_layer0.txt`, `map01_layer1.txt`, etc.
3. **Preview**: A composite image of the entire map.

