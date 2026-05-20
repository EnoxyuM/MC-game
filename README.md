[🎮 Click to play](https://enoxyum.github.io/MC-game/)
# Game with destructible endless MC terrain (Prototype)

## 📝 Description
A browser-based endless sandbox game featuring destructible terrain, physics, and persistent local saving. 

* **Endless Terrain:** Generates infinitely in every dimension *(Note: generation is currently basic and not completely random yet)*.
* **Destructible Terrain & Physics:** Fully destructible environment. Spawned objects interact correctly with the character, each other, and the terrain.
* **Progress Saving:** Every change you make to the terrain is automatically saved locally on your PC via `IndexedDB`. Pick up exactly where you left off!

## ⌨️ Controls

| Key / Input | Action |
| :--- | :--- |
| **W, A, S, D / Mouse** | Movement and camera control |
| **Hold R / F** | Increase (+) / Decrease (-) destruction & creation radius |
| **Q / E** | Destroy / Create terrain |
| **1, 2, 3, 4** | Spawn physical objects (cube, sphere, cylinder, etc.) |
| **T** | Switch to fly camera |

> ⚠️ **Warning:** When switching back from the *fly camera* to the *character camera*, the character will fall. To avoid the page getting stuck, please reload the page.
