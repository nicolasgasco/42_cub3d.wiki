- Map
```
struct OrientationCharsCounters {
   int    n_count = 0;
   int    e_count= 0;
   int    s_count = 0;
   int    w_count = 0;
} map_chars_counters;

typedef struct MapBlockData {
   char map_char;
   ...  
} map_block;

typedef struct MapData {
    struct    *map_chars_counters; 
    int    map_width; // in order to iterate
    int    map_height; // in order to iterate
    map_block    *map_blocks;
} t_map_data;
```