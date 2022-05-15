- Map
```
// Structure containing data related to each block of the map.

typedef struct MapBlockData {
   char map_char;
   ...  
} map_block;
```

```
// Structure containing all data related to map

typedef struct MapData {
    int    map_width;
    int    map_height;
    map_block    *map_blocks;
} t_map_data;
```