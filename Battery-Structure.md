# How to build   
* The structure must be a cuboid (can be not a cube)
* The side length must be between 3 and the configurable max size (but if it's too large, it will cause an error and the structure won't form)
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
* When you're done, right click the battery core with empty hand, this will start the structure validation. If will go though all the structure types and form the structure with the matched one, but if you 