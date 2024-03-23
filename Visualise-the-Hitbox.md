### Step 1
Create a remote event anywhere, but for this tutorial i will place it on ReplicatedStorage inside a folder called "Remotes".

![image](https://github.com/SlowGhost208/Hitbox/assets/61070584/95093f8b-fc08-4965-a086-b3f46425113b)

### Step 2
Place this code inside the HitboxModule.
```lua
if Players:GetPlayerFromCharacter(Char) then
	Remotes.Debug:FireClient(Players:GetPlayerFromCharacter(Char), FinalHitboxCFrame, self.Size)
end
```

![image](https://github.com/SlowGhost208/Hitbox/assets/61070584/98ec6fd3-0e30-45f3-addb-529de30714a7)

> **NOTE: If the module is used on server side, everyone else will be able to see the hitboxes.**
### Step 3
Use this code inside a [LocalScript](https://create.roblox.com/docs/reference/engine/classes/LocalScript) to detect the remote event being fired.
```lua
Remotes.Debug.OnClientEvent:Connect(function(CFrame : CFrame, Size : Vector3)
	-- Use a part to visualise the hitbox.
	local Visual = Instance.new("Part")
	Visual.Anchored = true 
	Visual.CanCollide = false
	Visual.Size = Size
	Visual.CFrame = CFrame
	Visual.Material = Enum.Material.Neon
	Visual.Transparency = 0.8
	Visual.Color = Color3.fromRGB(255, 0, 4)
	Visual.Parent = workspace.Visuals

	Debris:AddItem(Visual, 0.1)
end)
```

***

### Result
![image](https://github.com/SlowGhost208/Hitbox/assets/61070584/0e37cb75-21d5-4b1d-bff9-74ba99ab39c2)

![image](https://github.com/SlowGhost208/Hitbox/assets/61070584/b5552750-e954-4a20-afcf-e9e6a7797b63)
