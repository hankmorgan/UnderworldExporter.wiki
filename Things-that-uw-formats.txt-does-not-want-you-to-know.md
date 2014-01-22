Another fantastic resource but here are some additional bits of info.

## Traps.
Change terrain trap. Turns on set of tiles into another set of tiles. The properties of the trap itself indicate what happens. The x and y (positions within the tile not the tileX/Y values) indicate the dimension of the area to be affect. Zpos is the height of the new tiles. (Object.quality & 0x01) is the tile type. (Object.quality >>1)+210 is the floor texture (in uw1 at least).