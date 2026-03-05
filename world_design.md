# World Concept: The Claymation Athenaeum

**Theme & Biome:** An opulent, historic, grand library interior crafted with a distinctive stop-motion animation/claymation aesthetic. The texture of the world implies pliable materials, hand-sculpted details, and soft, tactile surfaces.
**Architecture:** Grand, 19th-century academic structure, emphasizing rich mahogany woods, ornate stonework, sweeping double-curved staircases, and towering arched windows. Passageways imply a labyrinthine network of adjoining reading rooms.
**Atmosphere:** Warm, inviting, well-lit with ambient sunlight and soft, flickering candlelight. The environment carries a sense of ancient academia, mystery, and tactile wonder.
**Technology Level:** Victorian-era scholarly (candles, globes, bound books, scrolls) blended with magical realism.

# Environment Layout

1. **Central Reading Hall (The Nexus):** A vast, open ground floor featuring rich, dark wooden floorboards. Scattered throughout are massive wooden reading tables, serving as collision obstacles and points of interest.
2. **The Perimeter:** Walls lined with floor-to-ceiling dark wooden bookshelves densely packed with books. Tall, arched windows break up the shelving, letting in shafts of warm light.
3. **The Grand Ascent:** A prominent, double-curved stone staircase with ornate balustrades anchors the back of the hall, sweeping up to a wraparound second-floor balcony.
4. **Passageways:** Multiple archways branch off the main hall, hinting at further exploration and serving as potential procedural generation nodes for additional rooms.

# Procedural Generation Rules

To ensure replayability and dynamic exploration, the environment uses a rule-based generation system:

- **Table & Object Scattering:** Tables are generated on the ground floor using a Poisson Disk Sampling algorithm to ensure even but random distribution, avoiding overlapping bounds. On each table, secondary objects (candelabras, stacks of books, scrolls, globes) are spawned via a randomized socket system.
- **Bookshelf Population:** The dense packing of books is achieved by procedurally instantiating "book blocks" (pre-combined meshes of varying widths, heights, and claymation colors) along the horizontal bounds of the shelf assets, introducing slight rotational noise for a handcrafted look.
- **Passageway Routing:** A grid-based cellular automata logic can be implemented to determine where archways spawn on the perimeter, dynamically linking to adjoining, newly generated library rooms.

# Asset List

**Environment:**
- `Env_Floor_WoodPlanks` (Clay texture, soft normal maps)
- `Env_Wall_Bookshelf_Base`
- `Env_Window_Arched_Tall`
- `Env_Stairs_DoubleCurved`
- `Env_Balustrade_Stone`
- `Env_Archway_Passage`

**Props (Interactable & Static):**
- `Prop_Table_Reading_Large` (Solid collider)
- `Prop_Globe_Antique`
- `Prop_Scroll_Open`
- `Prop_BookStack_Varied`
- `Prop_Candelabra_Lit`

**Character:**
- `Char_Cat_Plasticine_Black`: A small, black, stylized cat with prominent green eyes. Rigged for quadrupedal walking, featuring slightly jerky animation curves to mimic stop-motion.

# Lighting and Atmosphere System

- **Global Illumination:** Simulates warm, golden-hour sunlight streaming through the arched windows using a strong Directional Light with soft, high-resolution shadows.
- **Ambient Lighting:** High ambient light with a warm color temperature (e.g., `#d4a373`) to ensure visibility while maintaining the historic feel.
- **Point Lights (Candles):** Embedded in candelabras are low-intensity, warm point lights (`#ffb703`) with a slight, continuous intensity fluctuation (sine wave + noise) to mimic flickering flames.
- **Post-Processing (The Claymation Look):**
  - **Ambient Occlusion:** High intensity to emphasize the deep grooves and tactile nature of the "clay" shapes.
  - **Depth of Field:** A slight tilt-shift effect to make the environment look like a miniature diorama.
  - **Color Grading:** Rich, saturated colors (especially the deep blacks, warm woods, and the cat's vibrant green eyes).
  - **Framerate Limiter (Optional):** Rendering character animations at 12 or 24 FPS while moving the camera at 60 FPS to enhance the stop-motion illusion.

# Interaction Mechanics

- **Player Controller:** The player controls the `Char_Cat_Plasticine_Black`. Movement is grounded (WASD/Arrows), exploring the floor.
- **Collision:** All walls, bookshelves, the grand staircase, and reading tables have strict Box or Mesh Colliders. The cat uses a kinematic or dynamic rigid body that strictly bumps into these solids without passing through.
- **Prop Interaction:** Jumping onto tables (if implemented) or bumping into small scattered items (like a lone book on the floor) could apply physics forces, sending the clay props tumbling with a dull, heavy thud.
- **Camera:** A smooth follow camera (third-person perspective) that tracks the cat, utilizing collision detection to avoid clipping through the dense bookshelves and walls.
