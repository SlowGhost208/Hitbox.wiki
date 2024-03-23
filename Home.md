# Notes
The hitbox module MUST be run on server side.

# Examples
Here's a simple example of the usage of the module.
```lua
local Hitbox = HitboxModule.new(Char)
Hitbox.Size = Vector3.new(10,5,12)
Hitbox.Offset = CFrame.new(0, 0, -6.4)
Hitbox.AllowMultiHit = true
Hitbox.HitboxTime = 0.3

Hitbox.OnHit:Connect(function(EnemyChar : Model, EnemyHumanoid : Humanoid, EnemyRootPart : Part)
	EnemyHumanoid:TakeDamage(4) -- Damages the EnemyHumanoid health by 4.
end)
```

# Documentation
[Index and API](https://github.com/SlowGhost208/Hitbox/wiki/Hitbox-Index)