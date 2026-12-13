
-- SKYNET RED HIGHLIGHT
-- Pressione F para ligar/desligar

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")

local LocalPlayer = Players.LocalPlayer
local Enabled = false

local function ApplyHighlight(player)
    if player == LocalPlayer then return end

    local character = player.Character
    if not character then return end

    local old = character:FindFirstChild("SkynetHighlight")
    if old then
        old:Destroy()
    end

    if not Enabled then return end

    local highlight = Instance.new("Highlight")
    highlight.Name = "SkynetHighlight"
    highlight.Adornee = character
    highlight.FillColor = Color3.fromRGB(255, 0, 0)
    highlight.OutlineColor = Color3.fromRGB(255, 0, 0)
    highlight.FillTransparency = 0.5
    highlight.OutlineTransparency = 0
    highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
    highlight.Parent = character
end

local function SetupPlayer(player)
    player.CharacterAdded:Connect(function()
        task.wait(0.5)
        ApplyHighlight(player)
    end)

    if player.Character then
        ApplyHighlight(player)
    end
end

Players.PlayerAdded:Connect(SetupPlayer)

for _, player in ipairs(Players:GetPlayers()) do
    SetupPlayer(player)
end

Players.PlayerRemoving:Connect(function(player)
    if player.Character then
        local highlight = player.Character:FindFirstChild("SkynetHighlight")
        if highlight then
            highlight:Destroy()
        end
    end
end)

UserInputService.InputBegan:Connect(function(input, processed)
    if processed then return end

    if input.KeyCode == Enum.KeyCode.F then
        Enabled = not Enabled

        for _, player in ipairs(Players:GetPlayers()) do
            ApplyHighlight(player)
        end

        print("SKYNET:", Enabled and "ATIVADO" or "DESATIVADO")
    end
end)
