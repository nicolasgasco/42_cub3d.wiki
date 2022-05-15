- Map
```
// Structure containing data related to each block of the map.

typedef struct MapBlockData {
   char map_char;
   ...  
} map_block;
```
```
//Structure containing orientation paths
typedef struct OrientationData {
    char *no_path;
    char *so_path;
    char *we_path;
    char *ea_path;
} t_orientation_data;
```

```
// Structure containing all data related to map

typedef struct MapData {
    int    map_width;
    int    map_height;
    map_block    *map_blocks;
} t_map_data;
```