# How to build   
* The structure must be a cuboid (can be not a cube)
* The side length must be between 3 and the configurable max size (but because the way I detect the structure, if it's too large, it will cause an error and the structure won't form)
* There's 3 types of special block that's required for every battery type, all the blocks in the structure must match them for the structure to be vaild:
  * Frame (if there's no special instructions, the frame block should be the same as wall blocks):  
      ![](https://github.com/shBLOCK/ColossalBattery/blob/master/images/frame.png)
  * Wall:  
      ![](https://github.com/shBLOCK/ColossalBattery/blob/master/images/wall.png)
  * Filler:  
      ![](https://github.com/shBLOCK/ColossalBattery/blob/master/images/filler.png)
* There's 2 special blocks, they are valid blocks for every structure's frame and wall, but if the structure only have frame, it must be on the frame: 
  * Battery Core (every structure must have one and only one core)
  * Battery Interface
* The structure won't form if it touches another structure:   
  ![](https://github.com/shBLOCK/ColossalBattery/blob/master/images/touch_other.png)
* When you're done, right click the battery core with empty hand, this will start the structure validation. It will go though all the structure types and form the structure with the matched one, and send a success message to the chat. But if the structure didn't match any type, it will output error messages for every structure type (might improve the error message system in the future).   
  ![](https://github.com/shBLOCK/ColossalBattery/blob/master/images/basic_battery.png)   
* Note that the structure can be not-cube-shape, so you can also make batteries like these:   
  ![](https://github.com/shBLOCK/ColossalBattery/blob/master/images/long_battery.png)   
  ![](https://github.com/shBLOCK/ColossalBattery/blob/master/images/high_battery.png)   
* After the structure is formed, you can break any block in the structure to deconstruct it.   

# How to use
* The capacity and energy transfer rate of the structure is determined by the "valid material block" count in the structure, which is frame+wall+filler (Air also count), but battery core and battery interface doesn't count as valid material (energy transfer rate is per-structure, not per-face, so adding more interfaces won't help).   
* You can see the current stored power amount and the capacity of the structure by right click any block in the structure.
* The structure also have an energy bar that display how much energy it has:
  ![](https://github.com/shBLOCK/ColossalBattery/blob/master/images/energy_bar.png)
* Access the power:
  * Battery Core: you can access the power in the structure by the core, for example, you can connect a energy cable to the core if it support FE. But the core block won't actively input or output power, which means you have to "pump" the power in or out of the core.
  * Battery Interface: It have all the functionality that the core has, but it can also actively input or output the power (the I/O rate is equal to the energy transfer rate). You can shift-click the block to cycle between there modes (gray:normal, blue:auto input, orange:auto output)