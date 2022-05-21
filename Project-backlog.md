**Goal**: make a dynamic view inside a maze, in which you’ll have to find your way.

## Mandatory part
- Parsing map
    - Error handling
        1. Number of arguments
        2. File extension
        3. Type identifiers:
            - All present
            - No foreign identifier (error or ignore?)
            - NO, SO, WE, EA:
                - Path is valid
                - Not the same path
            - F, C:
                - In range (0 to 255)
                - Not the same color
        4. Map validation:
            - Only 6 possible characters: 1, 0, N, S, E, W
            - N, S, E, W:
                - Only one of them
            - Map surronded by walls (1)
    - Parsing:
        - Generate map `struct` with map data from file
        - Add new data to struct describing map (e.g. height and width)
- Window
    - Create window with appropriate size
        - Create connection with mlx API
        - Create window (1280 x 720):
            * game window (900 x 460)
            * HUD (bonus)
    - Hooks
        - X button
        - Esc
- Render map
    - Raycasting logic
- Player movement
    - Key bindings
    - Rotating view