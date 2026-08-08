-- ==========================================
-- IRON SOUL DUNGEON - FULL MAP RAID: XUYÊN TƯỜNG, NÉ KHI QUÁI GẦN SKILL
-- (CHỈ NÉ KHI QUÁI Ở GẦN VÀ DÙNG SKILL - KHÔNG NÉ OAN)
-- ==========================================

local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")
local VirtualInputManager = game:GetService("VirtualInputManager")
local VirtualUser = game:GetService("VirtualUser")

local LocalPlayer = Players.LocalPlayer

local success, parent = pcall(function() return CoreGui end)
if not success or not parent then parent = LocalPlayer:WaitForChild("PlayerGui") end

if parent:FindFirstChild("IronSoulCenterHub") then 
	parent.IronSoulCenterHub:Destroy() 
end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "IronSoulCenterHub"
ScreenGui.ResetOnSpawn = false
ScreenGui.DisplayOrder = 2147483647
ScreenGui.Parent = parent

local MainFrame = Instance.new("Frame", ScreenGui)
MainFrame.Size = UDim2.new(0, 300, 0, 240)
MainFrame.Position = UDim2.new(0.05, 0, 0.3, 0)
MainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 30)
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.Visible = true

Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 10)
local Stroke = Instance.new("UIStroke", MainFrame)
Stroke.Color = Color3.fromRGB(0, 255, 120)
Stroke.Thickness = 2

local Title = Instance.new("TextLabel", MainFrame)
Title.Size = UDim2.new(1, 0, 0, 35)
Title.BackgroundTransparency = 1
Title.Text = "NghiaSenPai Hub"
Title.TextColor3 = Color3.fromRGB(0, 255, 120)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 12

local SubInfo = Instance.new("TextLabel", MainFrame)
SubInfo.Size = UDim2.new(1, 0, 0, 20)
SubInfo.Position = UDim2.new(0, 0, 0, 32)
SubInfo.BackgroundTransparency = 1
SubInfo.Text = "Ẩn/Hiện Menu: Nhấn phím [ TAB ]"
SubInfo.TextColor3 = Color3.fromRGB(150, 150, 180)
SubInfo.Font = Enum.Font.Gotham
SubInfo.TextSize = 10

local ToggleBtn = Instance.new("TextButton", MainFrame)
ToggleBtn.Size = UDim2.new(0.9, 0, 0, 40)
ToggleBtn.Position = UDim2.new(0.05, 0, 0.45, 0)
ToggleBtn.BackgroundColor3 = Color3.fromRGB(180, 50, 50)
ToggleBtn.Text = "Auto Farm: [ TẮT ]"
ToggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
ToggleBtn.Font = Enum.Font.GothamBold
ToggleBtn.TextSize = 13
Instance.new("UICorner", ToggleBtn).CornerRadius = UDim.new(0, 8)

local WallToggleBtn = Instance.new("TextButton", MainFrame)
WallToggleBtn.Size = UDim2.new(0.9, 0, 0, 30)
WallToggleBtn.Position = UDim2.new(0.05, 0, 0.62, 0)
WallToggleBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 180)
WallToggleBtn.Text = "Xuyên Tường: [ BẬT ]"
WallToggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
WallToggleBtn.Font = Enum.Font.GothamBold
WallToggleBtn.TextSize = 11
Instance.new("UICorner", WallToggleBtn).CornerRadius = UDim.new(0, 5)

local SpeedLabel = Instance.new("TextLabel", MainFrame)
SpeedLabel.Size = UDim2.new(0.45, 0, 0, 25)
SpeedLabel.Position = UDim2.new(0.05, 0, 0.76, 0)
SpeedLabel.BackgroundTransparency = 1
SpeedLabel.Text = "Tốc độ bay (studs/s):"
SpeedLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
SpeedLabel.Font = Enum.Font.Gotham
SpeedLabel.TextSize = 11

local SpeedInput = Instance.new("TextBox", MainFrame)
SpeedInput.Size = UDim2.new(0.45, 0, 0, 25)
SpeedInput.Position = UDim2.new(0.52, 0, 0.76, 0)
SpeedInput.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
SpeedInput.TextColor3 = Color3.fromRGB(255, 255, 255)
SpeedInput.Font = Enum.Font.Gotham
SpeedInput.TextSize = 12
SpeedInput.Text = "100"
SpeedInput.PlaceholderText = "100"
Instance.new("UICorner", SpeedInput).CornerRadius = UDim.new(0, 5)

local HeightLabel = Instance.new("TextLabel", MainFrame)
HeightLabel.Size = UDim2.new(0.45, 0, 0, 25)
HeightLabel.Position = UDim2.new(0.05, 0, 0.87, 0)
HeightLabel.BackgroundTransparency = 1
HeightLabel.Text = "Độ cao đánh (studs):"
HeightLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
HeightLabel.Font = Enum.Font.Gotham
HeightLabel.TextSize = 11

local HeightInput = Instance.new("TextBox", MainFrame)
HeightInput.Size = UDim2.new(0.45, 0, 0, 25)
HeightInput.Position = UDim2.new(0.52, 0, 0.87, 0)
HeightInput.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
HeightInput.TextColor3 = Color3.fromRGB(255, 255, 255)
HeightInput.Font = Enum.Font.Gotham
HeightInput.TextSize = 12
HeightInput.Text = "15"
HeightInput.PlaceholderText = "15"
Instance.new("UICorner", HeightInput).CornerRadius = UDim.new(0, 5)

local DodgeLabel = Instance.new("TextLabel", MainFrame)
DodgeLabel.Size = UDim2.new(0.45, 0, 0, 25)
DodgeLabel.Position = UDim2.new(0.05, 0, 0.98, 0)
DodgeLabel.BackgroundTransparency = 1
DodgeLabel.Text = "Độ cao né (studs):"
DodgeLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
DodgeLabel.Font = Enum.Font.Gotham
DodgeLabel.TextSize = 11

local DodgeInput = Instance.new("TextBox", MainFrame)
DodgeInput.Size = UDim2.new(0.45, 0, 0, 25)
DodgeInput.Position = UDim2.new(0.52, 0, 0.98, 0)
DodgeInput.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
DodgeInput.TextColor3 = Color3.fromRGB(255, 255, 255)
DodgeInput.Font = Enum.Font.Gotham
DodgeInput.TextSize = 12
DodgeInput.Text = "50"
DodgeInput.PlaceholderText = "50"
Instance.new("UICorner", DodgeInput).CornerRadius = UDim.new(0, 5)

local isCenterActive = false
local isWallHackOn = true
local flySpeed = 100
local flyHeight = 15
local dodgeHeight = 50
local dodgeRange = 15 -- khoảng cách phát hiện skill để né
local targetEnemy = nil
local currentTargetRoot = nil
local isDodging = false
local dodgeTimer = 0
local dodgeDuration = 45
local dodgeCooldown = 0
local dodgeCooldownTime = 90

SpeedInput.FocusLost:Connect(function(enterPressed)
	if enterPressed then
		local newSpeed = tonumber(SpeedInput.Text)
		if newSpeed and newSpeed > 0 then
			flySpeed = newSpeed
		else
			SpeedInput.Text = tostring(flySpeed)
		end
	end
end)

HeightInput.FocusLost:Connect(function(enterPressed)
	if enterPressed then
		local newHeight = tonumber(HeightInput.Text)
		if newHeight and newHeight > 0 then
			flyHeight = newHeight
		else
			HeightInput.Text = tostring(flyHeight)
		end
	end
end)

DodgeInput.FocusLost:Connect(function(enterPressed)
	if enterPressed then
		local newDodge = tonumber(DodgeInput.Text)
		if newDodge and newDodge > 0 then
			dodgeHeight = newDodge
		else
			DodgeInput.Text = tostring(dodgeHeight)
		end
	end
end)

WallToggleBtn.MouseButton1Click:Connect(function()
	isWallHackOn = not isWallHackOn
	if isWallHackOn then
		WallToggleBtn.Text = "Xuyên Tường: [ BẬT ]"
		WallToggleBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 180)
	else
		WallToggleBtn.Text = "Xuyên Tường: [ TẮT ]"
		WallToggleBtn.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
	end
end)

ToggleBtn.MouseButton1Click:Connect(function()
	isCenterActive = not isCenterActive
	local char = LocalPlayer.Character
	local root = char and char:FindFirstChild("HumanoidRootPart")
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	
	if isCenterActive then
		ToggleBtn.Text = "Auto Farm: [ BẬT ]"
		ToggleBtn.BackgroundColor3 = Color3.fromRGB(40, 180, 90)
		if hum then hum.PlatformStand = true end
		targetEnemy = nil
		currentTargetRoot = nil
		isDodging = false
		dodgeTimer = 0
		dodgeCooldown = 0
	else
		ToggleBtn.Text = "Auto Farm: [ TẮT ]"
		ToggleBtn.BackgroundColor3 = Color3.fromRGB(180, 50, 50)
		if hum then hum.PlatformStand = false end
		if root then
			if root:FindFirstChild("FarmFlyVel") then root.FarmFlyVel:Destroy() end
			if root:FindFirstChild("FarmFlyGyro") then root.FarmFlyGyro:Destroy() end
		end
	end
end)

UserInputService.InputBegan:Connect(function(input, gpe)
	if input.KeyCode == Enum.KeyCode.Tab then
		MainFrame.Visible = not MainFrame.Visible
	end
end)

local lastSkillTime = 0
local skillCooldown = 0.4

local function enableWallHack()
	if not isWallHackOn then return end
	pcall(function()
		for _, obj in ipairs(Workspace:GetDescendants()) do
			if obj:IsA("BasePart") then
				local name = obj.Name:lower()
				if name:find("wall") or name:find("door") or name:find("gate") or name:find("barrier") or 
				   name:find("block") or name:find("collision") or name:find("column") or name:find("pillar") or
				   name:find("rock") or name:find("stone") or name:find("tree") or name:find("fence") or
				   name:find("railing") or name:find("barricade") or name:find("obstacle") then
					obj.CanCollide = false
				end
			end
		end
		
		local char = LocalPlayer.Character
		if char then
			for _, part in ipairs(char:GetDescendants()) do
				if part:IsA("BasePart") and part.CanCollide == true then
					part.CanCollide = false
				end
			end
		end
		
		for _, player in ipairs(Players:GetPlayers()) do
			if player ~= LocalPlayer and player.Character then
				for _, part in ipairs(player.Character:GetDescendants()) do
					if part:IsA("BasePart") and part.CanCollide == true then
						part.CanCollide = false
					end
				end
			end
		end
	end)
end

-- Kiểm tra quái có đang dùng skill VÀ ở gần mình không
local function isEnemyCastingSkillNearMe(enemy)
	if not enemy then return false end
	
	local char = LocalPlayer.Character
	if not char then return false end
	local myRoot = char:FindFirstChild("HumanoidRootPart")
	if not myRoot then return false end
	
	local hum = enemy:FindFirstChildOfClass("Humanoid")
	local root = enemy:FindFirstChild("HumanoidRootPart") or enemy.PrimaryPart
	
	if not hum or not root then return false end
	
	-- Kiểm tra khoảng cách - CHỈ né khi quái ở GẦN
	local dist = (myRoot.Position - root.Position).Magnitude
	if dist > dodgeRange then
		return false -- quá xa, không cần né
	end
	
	-- Kiểm tra animation skill
	local hasSkillAnim = false
	local animator = hum:FindFirstChildOfClass("Animator")
	if animator then
		for _, track in ipairs(animator:GetPlayingAnimationTracks()) do
			local animName = track.Animation.AnimationId:lower()
			if animName:find("skill") or animName:find("cast") or 
			   animName:find("spell") or animName:find("magic") or
			   animName:find("special") or animName:find("ultimate") or
			   animName:find("charge") or animName:find("ability") or
			   animName:find("finisher") or animName:find("heavy") or
			   animName:find("smash") or animName:find("burst") or
			   animName:find("blast") or animName:find("wave") or
			   animName:find("storm") or animName:find("rage") or
			   animName:find("combo2") or animName:find("combo3") then
				hasSkillAnim = true
				break
			end
		end
	end
	
	-- Kiểm tra vùng sát thương gần quái
	local hasDangerNearby = false
	for _, obj in ipairs(Workspace:GetDescendants()) do
		if obj:IsA("BasePart") then
			local name = obj.Name:lower()
			local parentName = obj.Parent and obj.Parent.Name:lower() or ""
			if (name:find("aoe") or name:find("explosion") or name:find("blast") or
			    name:find("skill") or name:find("magic") or name:find("spell") or
			    name:find("ultimate") or name:find("special") or
			    parentName:find("skill") or parentName:find("spell") or parentName:find("magic")) then
				local objDist = (obj.Position - root.Position).Magnitude
				if objDist < 20 then
					hasDangerNearby = true
					break
				end
			end
		end
	end
	
	-- Chỉ cần 1 trong 2 điều kiện + đang ở gần
	return hasSkillAnim or hasDangerNearby
end

local function triggerAttack()
	pcall(function()
		local char = LocalPlayer.Character
		if not char then return end
		local tool = char:FindFirstChildOfClass("Tool")

		if tool then tool:Activate() end
		VirtualUser:Button1Down(Vector2.new(0,0))
		task.wait(0.03)
		VirtualUser:Button1Up(Vector2.new(0,0))

		local currentTime = tick()
		if currentTime - lastSkillTime >= skillCooldown then
			lastSkillTime = currentTime
			local chosenKey = ({"Q","E"})[math.random(1,2)] == "Q" and Enum.KeyCode.Q or Enum.KeyCode.E
			
			VirtualInputManager:SendKeyEvent(true, chosenKey, false, game)
			task.wait(0.05)
			VirtualInputManager:SendKeyEvent(false, chosenKey, false, game)
		end
	end)
end

local function findNearestEnemy()
	local char = LocalPlayer.Character
	if not char then return nil, nil end
	local rootPart = char:FindFirstChild("HumanoidRootPart")
	if not rootPart then return nil, nil end
	
	local nearestDist = math.huge
	local nearestEnemy = nil
	local nearestRoot = nil
	
	for _, enemy in ipairs(Workspace:GetDescendants()) do
		if enemy:IsA("Model") and enemy ~= char then
			local enemyHum = enemy:FindFirstChildOfClass("Humanoid")
			local enemyRoot = enemy:FindFirstChild("HumanoidRootPart") or enemy.PrimaryPart
			
			if enemyHum and enemyRoot and enemyHum.Health > 0 then
				local isPlayer = Players:GetPlayerFromCharacter(enemy)
				local modelName = enemy.Name:lower()
				local isEnvironment = modelName:find("tree") or modelName:find("rock") or modelName:find("stone") or modelName:find("prop")
				
				if not isPlayer and not isEnvironment then
					local dist = (rootPart.Position - enemyRoot.Position).Magnitude
					if dist < nearestDist then
						nearestDist = dist
						nearestEnemy = enemy
						nearestRoot = enemyRoot
					end
				end
			end
		end
	end
	
	return nearestEnemy, nearestRoot
end

RunService.Heartbeat:Connect(function()
	if not isCenterActive then return end
	
	enableWallHack()
	
	pcall(function()
		local char = LocalPlayer.Character
		if not char then return end
		local rootPart = char:FindFirstChild("HumanoidRootPart")
		if not rootPart then return end
		
		local bv = rootPart:FindFirstChild("FarmFlyVel")
		local bg = rootPart:FindFirstChild("FarmFlyGyro")
		
		if not bv then
			bv = Instance.new("BodyVelocity")
			bv.Name = "FarmFlyVel"
			bv.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
			bv.Velocity = Vector3.new(0, 0, 0)
			bv.Parent = rootPart
		end
		
		if not bg then
			bg = Instance.new("BodyGyro")
			bg.Name = "FarmFlyGyro"
			bg.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
			bg.Parent = rootPart
		end
		
		if dodgeCooldown > 0 then
			dodgeCooldown = dodgeCooldown - 1
		end
		
		-- Đang trong trạng thái né
		if isDodging then
			dodgeTimer = dodgeTimer + 1
			
			local dodgePos = rootPart.Position + Vector3.new(0, dodgeHeight, 0)
			local direction = (dodgePos - rootPart.Position).Unit
			local distance = (dodgePos - rootPart.Position).Magnitude
			
			if distance > 3 then
				local speed = math.min(flySpeed * 2.5, distance * 4)
				bv.Velocity = direction * speed
			else
				bv.Velocity = Vector3.new(0, 0, 0)
			end
			
			if currentTargetRoot then
				bg.CFrame = CFrame.new(rootPart.Position, currentTargetRoot.Position)
			end
			
			if dodgeTimer >= dodgeDuration then
				isDodging = false
				dodgeTimer = 0
				dodgeCooldown = dodgeCooldownTime
			end
			return
		end
		
		-- Kiểm tra mục tiêu
		if targetEnemy and currentTargetRoot then
			local targetHum = targetEnemy:FindFirstChildOfClass("Humanoid")
			if not targetHum or targetHum.Health <= 0 then
				targetEnemy = nil
				currentTargetRoot = nil
			end
		end
		
		if not targetEnemy then
			targetEnemy, currentTargetRoot = findNearestEnemy()
		end
		
		if targetEnemy and currentTargetRoot then
			-- CHỈ né khi quái GẦN và đang dùng skill
			if dodgeCooldown <= 0 and isEnemyCastingSkillNearMe(targetEnemy) then
				isDodging = true
				dodgeTimer = 0
				return
			end
			
			-- Đánh quái bình thường
			local targetPos = currentTargetRoot.Position + Vector3.new(0, flyHeight, 0)
			local direction = (targetPos - rootPart.Position).Unit
			local distance = (targetPos - rootPart.Position).Magnitude
			
			if distance > 5 then
				local speed = math.min(flySpeed, distance * 2)
				bv.Velocity = direction * speed
				bg.CFrame = CFrame.new(rootPart.Position, rootPart.Position + direction * Vector3.new(1,0,1))
			else
				bv.Velocity = Vector3.new(0, 0, 0)
				bg.CFrame = CFrame.new(rootPart.Position, currentTargetRoot.Position)
				triggerAttack()
			end
		else
			bv.Velocity = Vector3.new(0, 0, 0)
		end
	end)
end)
