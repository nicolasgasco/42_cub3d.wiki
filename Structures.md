- Map
    - Map validation
    ```
    // Structure containing data used for map validation

    typedef struct MapValidationData {
        int    width;
        int    height;
        char   **map;
    } t_map_check_data;
    ```

```
// Structure containing data related to each block of the map.

typedef struct MapBlockData {
   char map_char;
   ...  
} t_map_block;
```
```
// Structure containing orientation paths

typedef struct OrientationData {
    char *no_path;
    char *so_path;
    char *we_path;
    char *ea_path;
} t_orientation_data;
```

```
// Structure containing floor and ceiling colors

typedef struct FloorCeilingColors {
    int *c_color = {0, 0, 0};
    int *f_color = {0, 0, 0};
} t_fc_colors;
```

```
// Structure containing all data related to map

typedef struct MapData {
    int                map_width;
    int                map_height;
    t_map_block        *map_blocks;
    t_orientation_data *orientation_paths;
    t_fc_colors        *floor_ceiling_colors;
} t_map_data;
```