local Players = game:GetService("Players")
local player = Players.LocalPlayer
local UIS = game:GetService("UserInputService")

-- GUI
local ScreenGui = Instance.new("ScreenGui", game.CoreGui)
ScreenGui.Name = "Lux hub"

local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 280, 0, 310)
MainFrame.Position = UDim2.new(0.1, 0, 0.1, 0)
MainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.Parent = ScreenGui

Instance.new("UICorner", MainFrame)

-- TÃ­tulo
local Title = Instance.new("TextLabel", MainFrame)
Title.Text = "PRIME HUB V1"
Title.Size = UDim2.new(1, 0, 0, 45)
Title.TextColor3 = Color3.new(1, 1, 1)
Title.BackgroundTransparency = 1
Title.Font = Enum.Font.GothamBold
Title.TextSize = 28

-- BotÃ£o Fechar
local Close = Instance.new("TextButton", MainFrame)
Close.Text = "X"
Close.Size = UDim2.new(0, 35, 0, 35)
Close.Position = UDim2.new(1, -35, 0, 0)
Close.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
Close.TextColor3 = Color3.new(1, 1, 1)
Close.Font = Enum.Font.GothamBold
Close.TextSize = 20
Close.MouseButton1Click:Connect(function()
	ScreenGui:Destroy()
end)

-- WalkSpeed travado no 114
local WalkSpeedBtn = Instance.new("TextButton", MainFrame)
WalkSpeedBtn.Text = "WalkSpeed 114"
WalkSpeedBtn.Size = UDim2.new(0.9, 0, 0, 40)
WalkSpeedBtn.Position = UDim2.new(0.05, 0, 0, 55)
WalkSpeedBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
WalkSpeedBtn.TextColor3 = Color3.new(1, 1, 1)
WalkSpeedBtn.Font = Enum.Font.GothamBold
WalkSpeedBtn.TextSize = 20

local walkspeedOn = false

local function keepSpeed()
	while walkspeedOn do
		local char = player.Character
		if char and char:FindFirstChildOfClass("Humanoid") then
			local humanoid = char:FindFirstChildOfClass("Humanoid")
			if humanoid.WalkSpeed ~= 114 then
				humanoid.WalkSpeed = 114
			end
		end
		wait(0.2)
	end
end

WalkSpeedBtn.MouseButton1Click:Connect(function()
	walkspeedOn = not walkspeedOn
	WalkSpeedBtn.Text = walkspeedOn and "WalkSpeed: ON" or "WalkSpeed 114"
	if walkspeedOn then
		keepSpeed()
	end
end)

player.CharacterAdded:Connect(function()
	wait(1)
	if walkspeedOn then
		keepSpeed()
	end
end)

-- Infinite Jump
local infiniteJump = false
local InfiniteJumpBtn = Instance.new("TextButton", MainFrame)
InfiniteJumpBtn.Text = "Infinite Jump"
InfiniteJumpBtn.Size = UDim2.new(0.9, 0, 0, 40)
InfiniteJumpBtn.Position = UDim2.new(0.05, 0, 0, 105)
InfiniteJumpBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
InfiniteJumpBtn.TextColor3 = Color3.new(1, 1, 1)
InfiniteJumpBtn.Font = Enum.Font.GothamBold
InfiniteJumpBtn.TextSize = 20
InfiniteJumpBtn.MouseButton1Click:Connect(function()
	infiniteJump = not infiniteJump
	InfiniteJumpBtn.Text = infiniteJump and "Infinite Jump: ON" or "Infinite Jump"
end)

UIS.JumpRequest:Connect(function()
	if infiniteJump and player.Character and player.Character:FindFirstChildOfClass("Humanoid") then
		player.Character.Humanoid:ChangeState("Jumping")
	end
end)

-- Jump Booster real (JumpPower 150 com ativaÃ§Ã£o/desativaÃ§Ã£o)
local jumpBoosterOn = false
local JumpBoosterBtn = Instance.new("TextButton", MainFrame)
JumpBoosterBtn.Text = "JumpBooster"
JumpBoosterBtn.Size = UDim2.new(0.9, 0, 0, 40)
JumpBoosterBtn.Position = UDim2.new(0.05, 0, 0, 155)
JumpBoosterBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
JumpBoosterBtn.TextColor3 = Color3.new(1, 1, 1)
JumpBoosterBtn.Font = Enum.Font.GothamBold
JumpBoosterBtn.TextSize = 20

local function applyJumpPower()
	if jumpBoosterOn and player.Character then
		local hum = player.Character:FindFirstChildOfClass("Humanoid")
		if hum then
			hum.UseJumpPower = true
			hum.JumpPower = 150
		end
	end
end

JumpBoosterBtn.MouseButton1Click:Connect(function()
	jumpBoosterOn = not jumpBoosterOn
	JumpBoosterBtn.Text = jumpBoosterOn and "JumpBooster: ON" or "JumpBooster"
	applyJumpPower()
end)

player.CharacterAdded:Connect(function()
	wait(1)
	if jumpBoosterOn then
		applyJumpPower()
	end
end)

-- ESP Players (Highlight)
local espEnabled = false
local ESPBtn = Instance.new("TextButton", MainFrame)
ESPBtn.Text = "ESP Players"
ESPBtn.Size = UDim2.new(0.9, 0, 0, 40)
ESPBtn.Position = UDim2.new(0.05, 0, 0, 205)
ESPBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
ESPBtn.TextColor3 = Color3.new(1, 1, 1)
ESPBtn.Font = Enum.Font.GothamBold
ESPBtn.TextSize = 20

local function createESP(plr)
	if plr == player then return end
	if plr.Character and not plr.Character:FindFirstChild("ESP_HIGHLIGHT") then
		local highlight = Instance.new("Highlight")
		highlight.Name = "ESP_HIGHLIGHT"
		highlight.FillColor = Color3.fromRGB(255, 0, 0)
		highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
		highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
		highlight.Adornee = plr.Character
		highlight.Parent = plr.Character
	end
end

local function removeESP(plr)
	if plr.Character and plr.Character:FindFirstChild("ESP_HIGHLIGHT") then
		plr.Character.ESP_HIGHLIGHT:Destroy()
	end
end

ESPBtn.MouseButton1Click:Connect(function()
	espEnabled = not espEnabled
	ESPBtn.Text = espEnabled and "ESP: ON" or "ESP Players"

	for _, plr in pairs(Players:GetPlayers()) do
		if espEnabled then
			createESP(plr)
		else
			removeESP(plr)
		end
	end
end)

Players.PlayerAdded:Connect(function(plr)
	plr.CharacterAdded:Connect(function()
		wait(1)
		if espEnabled then
			createESP(plr)
		end
	end)
end)

-- Adiciona ao Frame
WalkSpeedBtn.Parent = MainFrame
InfiniteJumpBtn.Parent = MainFrame
JumpBoosterBtn.Parent = MainFrame
ESPBtn.Parent = MainFrame
