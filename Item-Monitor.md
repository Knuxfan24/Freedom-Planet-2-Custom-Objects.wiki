A Sonic styled item monitor, acting as a stand in to Freedom Planet 2's own item box.

### Usage

#### Unity Scene Object Setup

![](./images/monitor_unityobject.png) | 
|:--:| 
| *A monitor's base object in the Unity Editor, taken from Proto Palace Zone in my [Hidden Palace Zone mod](https://github.com/Knuxfan24/Freedom-Planet-2-Hidden-Palace-Zone-Mod).* |

This script needs to be added to an object that contains a Sprite Renderer, an Animator and a 2D Box Collider. In addition, this object needs to have a child object with a Sprite Renderer and an Animator of its own.

#### Animator Setup
![](./images/monitor_baseanimator.png) | 
|:--:| 
| *The Animator setup expected by the monitor's base.* |

The main monitor object's Animator is rather simple, only requiring two animations. While the name of the first one (named Idle in my example pictured above), the second animation MUST be called `Broken`.

This is the animation that the monitor's object will switch to upon being hit. In most cases, this will simply be a static sprite of the monitor's remains.

![](./images/monitor_displayanimator.png) | 
|:--:| 
| *The Animator setup expected by the monitor's display.* |

The animator for the monitor's child object is more complex, having animation sets for the different items the monitor can provide to the player. For full compatibility all of these animations should be included in your animator, though the default animation doesn't matter; as the object's idle state will overwrite the animation that is playing if it isn't the correct one.

For ease of reference, the animation names and the item that they give are: 

Name|Item
----|---------
WoodShield|A Wood Shield
EarthShield|An Earth Shield
AquaShield|A Water Shield
FireShield|A Fire Shield
MetalShield|A Metal Shield
Crystals|10 Crystal Shards
LifePetals|7 Life Petals (equivalent to half of the player's health bar)
Invincibility|Invincibility
BloodCrystals|3 Life Petals (equivalent to one and a half points on the player's health bar) and 5 Crystal Shards.
1UP|A generic extra life, used if the player character's ID is 5 or higher.
1UP_Lilac|An extra life, used if the player character is 0.
1UP_Carol|An extra life, used if the player character is either 1 or 2.
1UP_Milla|An extra life, used if the player character is 3.
1UP_Neera|An extra life, used if the player character is 4.
Merga|Damages the player for a full point of health.

#### Script Creation

![](./images/monitor_creation.png) | 
|:--:| 
| *The code used to add the script to the monitor objects in my [Hidden Palace Zone mod](https://github.com/Knuxfan24/Freedom-Planet-2-Hidden-Palace-Zone-Mod).* |

To attach the monitor script to an object in your stage mod, I recommend adding a Harmony patch on FPStage's Start function. In my example, I am checking if the loaded scene is either `ProtoPalace` or `HiddenPalace2013` then finding every object in the scene that have a name beginning with `Monitor` (as I named all of them as `Monitor[Item]`).

Then I loop through each object, splitting the name on a space and discarding anything past the first (to remove any (1), (2), etc identifiers). The next step is to actually create the montior's script, which is done with the `ItemMonitor monitorScript = monitor.AddComponent<ItemMonitor>();` line, adding it as a component to the base object while also keeping a reference of it to further modify. Be sure to specify the asset bundle containing your monitor's sounds next, as the object will not function without one (simply printing an error to the BepInEx console before deleting itself)!

If needed, we can choose to change the sound references away from the default Sonic Origins/Sonic Mania names (as seen in the example, as I used different names for the sounds in Hidden Palace Zone, mostly copied from my [Sonic mod](https://github.com/Knuxfan24/Freedom-Planet-2-Sonic-Mod)).

The final step is to assign the monitor's type. For Hidden Palace, I did this using the name split and a switch statement, checking the monitor's name and setting the `itemType` variable on the monitor script to the approriate type. I did also have a default state to print an error and delete the monitor if I didn't have a match, but this is not a hard requirement, as unassigned monitors will default to being a Wood Shield.

> **Note:**
> If the monitor type is manually set to Lilac1UP, Carol1UP, Milla1UP or Neera1UP then it will use that character's animator, even if the player character is not the intended one. For most cases, the regular ExtraLife type will be desired instead.

> **Note:**
> If the player has a Shield Charm equipped, then all Shield Monitors will be changed to the approriate type. This also applies to the Rainbow Charm's randomisation (which also factors in Invincibility Monitors).

> **Note:**
> if the player has the Items To Bombs Brave Stone equipped, then all monitors will be changed to the Merga type.

> **Note:**
> If the player has the No Petals Brave Stone equipped, then all Life Petal Monitors will be changed to Crystal Shard Monitors. Likewise, the More Petals Brave Stone will change all Crystal Shard Monitors into Life Petal Monitors. If both are equipped, then all Life Petal Monitors and all Crystal Shard Monitors will be changed into Blood Crystal Monitors.