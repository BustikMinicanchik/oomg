local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")

local enabled = true
local highlights = {}

local COLOR_ENEMY = Color3.fromRGB(255, 60, 60)
local COLOR_ALLY = Color3.fromRGB(60, 255, 60)

local function getTeamColor(plr)
	-- если в игре есть команды
	if plr.Team then
		return plr.Team == Players.LocalPlayer.Team and COLOR_ALLY or COLOR_ENEMY
	end
	return COLOR_ENEMY
end

local function addESP(char, plr)
	if highlights[plr] then return end
	local h = Instance.new("Highlight")
	h.Name = "ESP"
	h.FillColor = getTeamColor(plr)
	h.FillTransparency = 0.6 -- сквозь стены видно
	h.OutlineColor = getTeamColor(plr)
	h.OutlineTransparency = 0
	h.Parent = char
	highlights[plr] = h
end

local function removeESP(plr)
	if highlights[plr] then
		highlights[plr]:Destroy()
		highlights[plr] = nil
	end
end

local function setup(plr)
	plr.CharacterAdded:Connect(function(char)
		if enabled then addESP(char, plr) end
	end)
	plr.CharacterRemoving:Connect(function()
		removeESP(plr)
	end)
	if plr.Character then
		addESP(plr.Character, plr)
	end
end

for _, plr in ipairs(Players:GetPlayers()) do
	if plr ~= Players.LocalPlayer then
		setup(plr)
	end
end

Players.PlayerAdded:Connect(setup)
Players.PlayerRemoving:Connect(removeESP)

-- переключение по клавише E
UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if gameProcessed then return end
	if input.KeyCode == Enum.KeyCode.E then
		enabled = not enabled
		for plr, h in pairs(highlights) do
			h.Enabled = enabled
		end
	end
end)
