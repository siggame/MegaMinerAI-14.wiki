### Mother ([Texas Blueweed](http://www.bamertseed.com/images/forbs/Texas-Blueweed.jpg))
- Can act as a spawner with larger range
- No Strength

### Choker ([Bindweed](http://en.wikipedia.org/wiki/Convolvulaceae))
- Strength increases attack damage
- Short range

### Spawner ([Dandelion](http://en.wikipedia.org/wiki/Taraxacum))
- Player germinate within the range of this plant
- Allied plants can uproot from one location inside the range of this plant to another location within the range of this plant
- No Strength

### Soaker ([Moss](http://en.wikipedia.org/wiki/Moss))
- Sitting in pool increases strength
- Soaker does not take damage from pools
- Radiate causes buff on allied plant
- Higher strength gives larger buff
- Cannot radiate/buff another soaker

### [Bumbleweed](http://en.wikipedia.org/wiki/Africanized_bee)
- Medic (radiate lowers an allied plant's rads)
- Strength increases heal amount
- Can move without needing a Spawner in range.

### [Aralia](http://en.wikipedia.org/wiki/Aralia_elata)
- Strength increases attack range

### [Titan](http://en.wikipedia.org/wiki/Amorphophallus_titanum)
- All enemy plants within this plant's range are debuffed
- The amount of debuff is currently given by a global constant (not the strength)
- Can effect the soaker

### [Toxic Pool](http://i.imgur.com/ZHkQmBb.png)
- All plants besides the soaker take damage when in a pool (this amount is given by a global constant)
- All plants gain strength when in a pool (this amount is given by a global constant)
- Range determines radius
- Strength determines amount left
- When strength reaches 0, the toxic pool disappears
- Has an Owner of 2
- Strength decreases by 1 each turn for each plant sitting in its range
