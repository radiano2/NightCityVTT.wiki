# 2D VTT Map Building Features for Modern/Cyberpunk Settings

This document outlines best practices and advanced features found in modern Virtual Tabletop (VTT) platforms (like Foundry VTT and Roll20), specifically tailored for a PixiJS-based implementation focused on modern and cyberpunk themes.

---

## 1. Dynamic Lighting & Vision Systems
Lighting is crucial for establishing the cyberpunk aesthetic (neon glows, dark alleys, flickering signs).
*   **Light Sources:** Support for point lights (bulbs) and directional spotlights (flashlights, vehicle headlights, security cameras). Include parameters for color, intensity, and animation (pulse, flicker, strobe).
*   **Fog of War (FoW) & Line of Sight (LoS):** Use raycasting to calculate visibility from the token's perspective. Areas outside LoS should be hidden (black) or remembered (dimmed/greyscale).
*   **Wall Types & Properties:**
    *   *Standard Walls:* Block both movement and vision (concrete, brick).
    *   *Transparent Walls:* Block movement but allow vision (glass, chain-link fences, force fields).
    *   *Terrain Walls:* Block vision only if a second terrain wall is behind it (for representing elevation or thick smoke).
    *   *Doors:* Toggleable walls that can be opened/closed or locked.
    *   *One-Way Walls:* One-way mirrors typical in interrogation rooms.

## 2. Advanced Object & Token Interactions
Modern combat requires tactical environments with interactable elements.
*   **Interactive Props:** Terminals, control panels, or keypads that players can interact with to toggle lights, open doors, or disable alarms.
*   **Cover System Mechanics:** Tags or layers indicating cover (Half-Cover, Full-Cover) that can visually affect the grid or integrate with the combat system to provide defensive bonuses.
*   **Hazard Zones:** Defined polygon areas for environmental damage (e.g., toxic spills, electrified puddles, steam vents).

## 3. Multi-Level Maps & Elevation
Cyberpunk maps often feature extreme verticality (skyscrapers, multi-story clubs).
*   **Elevation Markers:** Assign height values to tokens and terrain.
*   **Multi-Floor Support:** Switchable map layers representing different building floors.
*   **Overhead Tiles (Roofs):** Image layers that disappear or turn transparent when a player token moves underneath them, allowing seamless transitions from street level to indoors without switching maps.

## 4. Cyberpunk-Specific Mechanics
*   **The Cyberspace / Meatspace Overlay:** A toggleable secondary view. While physical characters see the real world, a "Decker/Hacker" can see a digital overlay showing data nodes, network connections, and security ICE tied to physical map objects.
*   **Security Camera Vision Cones:** Automated "NPC" tokens that sweep an area. If a player token's center enters the vision cone, it triggers an event.

## 5. Audio & Ambience (Spatial Sound)
*   **Local Ambient Sounds:** Audio sources placed on the map (e.g., a buzzing neon sign, club music, a humming server rack). The volume scales based on the token's distance from the source.
*   **Global Weather Effects:** PixiJS particle systems for rain, smog, or falling ash across the entire map.

## 6. Editor & Workflow Best Practices (for PixiJS)
*   **Z-Index Layering:** Implement strict layering: Background -> Grid -> Floor Decals (blood, dirt) -> Walls/Furniture -> Tokens -> Roofs -> Lighting/Weather.
*   **Prefabs:** Allow the GM to group multiple objects (a desk, a computer, a chair, and a light source) into a single reusable "prefab".
*   **Asset Management:** Support for WebP formats for high-quality, low-bandwidth textures.
