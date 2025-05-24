A script that constructs a waterfall created out of three individual template objects.

### Usage

#### Unity Scene Object Setup

![](./images/hpzwaterfall_unityobject.png) | 
|:--:| 
| *The three template segments shown in the Unity Editor, taken from Proto Palace Zone in my [Hidden Palace Zone mod](https://github.com/Knuxfan24/Freedom-Planet-2-Hidden-Palace-Zone-Mod).* |

This script should be added to a placeholder object that serves as the top of the waterfall. In addition, three objects with the names `WaterfallTop`, `WaterfallMiddle` and `WaterfallBottom` MUST be located somewhere in the scene (usually placed out of bounds beyond the left border). These objects should have a Sprite Renderer component with a sprite that is (ideally) 32 pixels tall (as each segment is placed 32 pixels lower than the previous one; however the final segment is then moved up by 16 pixels). If any of these three objects are missing, then the object that the script is attached to will simply print an error to the BepInEx console before deleting itself.

#### Script Creation

![](./images/hpzwaterfall_creation.png) | 
|:--:| 
| *The code used to add the script to the waterfall placeholder objects in my [Hidden Palace Zone mod](https://github.com/Knuxfan24/Freedom-Planet-2-Hidden-Palace-Zone-Mod).* |

To attach the monitor script to an object in your stage mod, I recommend adding a Harmony patch on FPStage's Start function. In my example I am looking for every object where the name begins with `Waterfall` checking the name of the active scene in a switch statement. If the scene is either `ProtoPalace` or `HiddenPalace2013`, then I loop through the object list and check each object's full name. If the name matches one of the enteries in the switch statement, then `AddComponent<HPZWaterfall>()` is called on it, alongside specifying a value for `segmentCount`, which controls how many segments should be added (the top segment is NOT included in this count, but the bottom segment is).

> **Note:**
> Once the waterfall is created, the object this script is attached to gets deleted!