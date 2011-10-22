Height maps (data/*.hmap) have the (binary) format:

<pre>
Uint16 map width
Uint16 map height
Sint16[width*height] elements (with elevation in meters)
</pre>

Currently, only Earth uses a custom heightmap.
