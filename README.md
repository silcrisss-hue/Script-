-- 🩸 BROOKHAVEN SPAM V15 - CHAT VISÍVEL FIX DEFINITIVO
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local UserInputService = game:GetService("UserInputService")
local Chat = game:GetService("Chat")
local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local comandos = {
    "/Mat [SEM ERRO] ---TRIKZZY PAE",
    "/render",
    "/amarra",
    "/pegar",
    "/kit"
}

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "SpamV15"
screenGui.ResetOnSpawn = false
screenGui.Parent = playerGui

-- BOTÃO MINI VERMELHO
local btnToggle = Instance.new("TextButton")
btnToggle.Size = UDim2.new(0, 55, 0, 55)
btnToggle.Position = UDim2.new(0, 15, 0, 15)
btnToggle.BackgroundColor3 = Color3.new(1, 0, 0)
btnToggle.Text = "🩸"
btnToggle.TextScaled = true
btnToggle.Font = Enum.Font.SourceSansBold
btnToggle.Parent = screenGui

-- FRAME PRINCIPAL (MOVÍVEL)
local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 290, 0, 340)
frame.Position = UDim2.new(0.5, -145, 0.5, -170)
frame.BackgroundColor3 = Color3.new(0.08, 0.08, 0.12)
frame.Active = true
frame.Draggable = true
frame.Visible = false
frame.Parent = screenGui

-- TÍTULO
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -40, 0, 35)
title.Position = UDim2.new(0, 10, 0, 5)
title.BackgroundTransparency = 1
title.Text = "🩸 BROOKHAVEN SPAM V15 - CHAT FIX"
title.TextColor3 = Color3.new(1,1,1)
title.TextScaled = true
title.Font = Enum.Font.SourceSansBold
title.Parent = frame

-- BOTÃO FECHAR
local btnClose = Instance.new("TextButton")
btnClose.Size = UDim2.new(0, 30, 0, 30)
btnClose.Position = UDim2.new(1, -35, 0, 5)
btnClose.BackgroundColor3 = Color3.new(1, 0.2, 0.2)
btnClose.Text = "X"
btnClose.TextScaled = true
btnClose.Font = Enum.Font.SourceSansBold
btnClose.Parent = frame

-- BOTÕES COMANDOS - FIX DEFINITIVO VISÍVEL
local y = 50
for i, cmd in pairs(comandos) do
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, -20, 0, 45)
    btn.Position = UDim2.new(0, 10, 0, y)
    btn.BackgroundColor3 = Color3.fromRGB(45, 45, 140)
    btn.Text = cmd
    btn.TextScaled = true
    btn.Font = Enum.Font.SourceSansBold
    btn.TextColor3 = Color3.new(1,1,1)
    btn.Parent = frame
    
    btn.MouseButton1Click:Connect(function()
        -- ✅ MÉTODO 1: CHAT BALÃO (SEMPRE VISÍVEL)
        if player.Character and player.Character:FindFirstChild("Head") then
            Chat:Chat(player.Character.Head, cmd, Enum.ChatColor.White)
        end
        
        -- ✅ MÉTODO 2: ReplicatedStorage (chat global)
        pcall(function()
            local chatEvents = ReplicatedStorage:FindFirstChild("DefaultChatSystemChatEvents")
            if chatEvents then
                local sayRequest = chatEvents:FindFirstChild("SayMessageRequest")
                if sayRequest then
                    sayRequest:FireServer(cmd, "All")
                end
            end
        end)
        
        -- ✅ MÉTODO 3: TextChatService (novo sistema)
        pcall(function()
            local tcs = game:GetService("TextChatService")
            local channels = tcs:FindFirstChild("TextChannels")
            if channels then
                local general = channels:FindFirstChild("RBXGeneral")
                if general then
                    general:SendAsync(cmd)
                end
            end
        end)
        
        print("🌐 " .. cmd .. " → ENVIADO PARA TODOS!")
    end)
    
    y = y + 52
end

-- CONTROLES GUI
btnToggle.MouseButton1Click:Connect(function()
    frame.Visible = not frame.Visible
end)

btnClose.MouseButton1Click:Connect(function()
    frame.Visible = false
end)

UserInputService.InputBegan:Connect(function(input)
    if input.KeyCode == Enum.KeyCode.Insert then
        frame.Visible = not frame.Visible
    end
end)

print("🩸 V15 CARREGADO - 3 MÉTODOS CHAT!")
print("🔴 VERMELHO = ABRE | 👁️ BALÃO + CHAT GLOBAL")
