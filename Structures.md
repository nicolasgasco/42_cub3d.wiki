- Map
```
typedef MapData {
    struct    *map_chars_counters {
        int    n_count = 0;
        int    e_count= 0;
        int    s_count = 0;
        int    w_count = 0;
    }
    int    map_width; // in order to iterate
    int    map_height; // in order to iterate
    struct    *map_data = [[{char    map_char}, {}], ...];
} t_map_data;
```