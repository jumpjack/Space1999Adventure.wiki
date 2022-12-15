Log of activities and attempts performed to port the game to jabascript:

* Converted map to Tiled format TMX.
* Added collision regions to map, once per tile, using my own tool.

Engines tested:

- **MelonJS**
    - documentation available: yes
    - active: yes
    - community/support: yes        
    * Changed player speed from 2.5 to 1.0.
    * Reduced player size from 16,16,16,16 to 8,8,8,8.
    * Changed controls from horiz/vert to diag.
    * Added debug plugin: copied debugPanel.js in /js folder from [here](https://github.com/melonjs/examples/blob/d929c937990a0bddc6f18b91c556d91c8417a0c2/text/plugin/debug/debugPanel.js) and refereced in index.js as explained [here](http://melonjs.github.io/tutorial-platformer/tutorial_step2/index.html) ; enable by adding #debug at the end of the url, the press S to show/hide data, and click on "hitbox" to show collision areas.
    - can be used offline: no
    - map:  ok
    - levels: **nok - only one level loaded from TMX**
    - collisions: ok
    - occlusions: **I'm stuck**: player is drawn in front or behind all tiles depending on position of layer; **[swithicing](https://github.com/jumpjack/WrightIsometricTest) to "[Wright!](https://github.com/kesiev/Wright)" engine for further testing**
    - player sprite: to do
    - objects: to do
    - achievements: to do
- **Wright!**:
    - documentation available: no
    - active: yes
    - community/support: yes, on Discord
    - can be used offline: ok
    - map: ok
    - levels: ok
    - collisions: only one isometric demo exists, designed for a specific size of tiles (32x32) and map (8x8); source code should be modified to support specific tiles dimensions of Space1999 (24x12) and specific map dimensions (10x10), but "Wright!" uses a very complex proprietary "JSON language"; **switching to "jsIso" engine for further testing**
    - occlusions: as above
    - player sprite: ok
    - objects: to do
    - achievements: to do
- **jsIso**:
    - documentation available: no
    - active: no, discontinued
    - community/support: no
    - can be used offline: no
    - map: **partially ok**
        - empty tiles support: **no, had to edit source**
        - tile flipping support: **no, need to edit source code, or to create one flipped version of each tile**
        - levels: **not supported, source to be edited**
    - collisions: ok
    - occlusions: ok
    - objects: to do
    - achievements: to do
- **Phaser3**
   - documentation available: yes
    - active: yes
    - community/support: yes
    - can be used offline: no
    - map: 
        - empty tiles support: yes
        - tile flipping support: yes
        - levels support: ok
    - collisions: **implemented manually**
    - occlusions: ok (**almost...**)
    - objects: ok
    - achievements: to do


