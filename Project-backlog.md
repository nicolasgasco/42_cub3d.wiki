# Project backlog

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
- Window
- Render map
- Player movement