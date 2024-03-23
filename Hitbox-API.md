# Properties
### _[boolean](https://create.roblox.com/docs/luau/booleans)_ DotProduct
If true, then whenever the Character walks the hitbox will move in front of their RootPart

### _[boolean](https://create.roblox.com/docs/luau/booleans)_ AllowMultiHit
If true, the hitbox will be able to detect more than one targets. Otherwise if not, the hitbox will stop upon hitting a single target.

### _[boolean](https://create.roblox.com/docs/luau/booleans)_ IgnoreIFrames
This is a miscellaneous property of which it will detect if the target has the Attribute "IFrames". If true, it ignores targets that has the Attribute "IFrame" and continue its function.

### _[Vector3](https://create.roblox.com/docs/reference/engine/datatypes/Vector3)_ Size
The HitboxObject size.

### _[CFrame](https://create.roblox.com/docs/reference/engine/datatypes/CFrame)_ Offset
The HitboxObject position from Character's RootPart.

### _[numbers](https://create.roblox.com/docs/luau/numbers)_ HitboxTime
A timer for HitboxObject to stay.

# Events
### _[RBXScriptSignal](https://developer.roblox.com/en-us/api-reference/datatype/RBXScriptSignal)_ OnHit ( _[Model](https://create.roblox.com/docs/reference/engine/classes/Model)_ TargetCharacter, _[Humanoid](https://create.roblox.com/docs/reference/engine/classes/Model)_ TargetHumanoid, _[basePart](https://developer.roblox.com/en-us/api-reference/class/BasePart)_ TargetRootPart )
Fires when a target touches the HitboxObject.