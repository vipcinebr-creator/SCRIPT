--====================================================
-- 📌 PARTE 1 – Serviços e Configurações Iniciais
--====================================================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Camera = workspace.CurrentCamera
local TweenService = game:GetService("TweenService")
local localPlayer = Players.LocalPlayer

_G.AimbotEnabled = false
_G.ESPEnabled = false
_G.TracerEnabled = false
_G.ShowFOV = false
_G.FOVSize = 120

local espData = {}
local tracers = {}

--====================================================
-- 📌 PARTE 2 – Funções de Utilidade
--====================================================
local function isEnemy(pl)
    return pl ~= localPlayer and (pl.Team ~= localPlayer.Team or not pl.Team)
end

local function isVisible(part)
    local origin = Camera.CFrame.Position
    local direction = (part.Position - origin).Unit * (part.Position - origin).Magnitude
    local ray = Ray.new(origin, direction)
    local hit = workspace:FindPartOnRay(ray, localPlayer.Character, false, true)
    return not hit or hit:IsDescendantOf(part.Parent)
end

--====================================================
-- 📌 PARTE 3 – ESP Players + Barra de Vida Moderna
--====================================================
local function addESP(player)
    if player == localPlayer or not isEnemy(player) then return end

    local function setupESP(char)
        local humanoid = char:WaitForChild("Humanoid")
        local rootPart = char:WaitForChild("HumanoidRootPart")

        local highlight = Instance.new("Highlight")
        highlight.FillTransparency = 1
        highlight.OutlineColor = Color3.fromRGB(255, 0, 0)
        highlight.OutlineTransparency = 0
        highlight.Parent = char

        local billboard = Instance.new("BillboardGui")
        billboard.Size = UDim2.new(0, 100, 0, 40)
        billboard.Adornee = rootPart
        billboard.AlwaysOnTop = true
        billboard.Parent = char

        local frame = Instance.new("Frame", billboard)
        frame.Size = UDim2.new(1,0,1,0)
        frame.BackgroundTransparency = 1

        espData[player] = {
            humanoid = humanoid,
            rootPart = rootPart,
            highlight = highlight,
            infoText = frame
        }
    end

    if player.Character then setupESP(player.Character) end
    player.CharacterAdded:Connect(setupESP)
end

for _,pl in pairs(Players:GetPlayers()) do addESP(pl) end
Players.PlayerAdded:Connect(addESP)

--====================================================
-- 📌 PARTE 4 – AimBot, FOV Circle e Tracers
--====================================================
local fovCircle = Drawing.new("Circle")
fovCircle.Color = Color3.fromRGB(0,255,0)
fovCircle.Thickness = 2
fovCircle.NumSides = 100
fovCircle.Filled = false
fovCircle.Visible = false

local function findTarget()
    local center = Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2)
    local best, bestDist = nil, _G.FOVSize
    for pl,data in pairs(espData) do
        if isEnemy(pl) and data.humanoid and data.humanoid.Health > 0 and isVisible(data.rootPart) then
            local screenPos, onScreen = Camera:WorldToViewportPoint(data.rootPart.Position)
            if onScreen then
                local dist = (Vector2.new(screenPos.X,screenPos.Y)-center).Magnitude
                if dist < bestDist then
                    bestDist = dist
                    best = data.rootPart
                end
            end
        end
    end
    return best
end

RunService.RenderStepped:Connect(function()
    -- Circle FOV
    fovCircle.Radius = _G.FOVSize
    fovCircle.Position = Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2)
    fovCircle.Visible = _G.ShowFOV

    -- Apagar tracers antigos
    for _,line in pairs(tracers) do line:Remove() end
    tracers = {}

    -- Criar tracers
    if _G.TracerEnabled then
        for pl,data in pairs(espData) do
            if isEnemy(pl) and data.humanoid and data.humanoid.Health > 0 then
                local line = Drawing.new("Line")
                local screenPos, onScreen = Camera:WorldToViewportPoint(data.rootPart.Position)
                if onScreen then
                    line.From = Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y)
                    line.To = Vector2.new(screenPos.X, screenPos.Y)
                    line.Color = Color3.fromRGB(0,255,0)
                    line.Thickness = 1.5
                    line.Visible = true
                end
                table.insert(tracers, line)
            end
        end
    end

    -- Barra de Vida ESP
    for pl,data in pairs(espData) do
        if data.humanoid and data.humanoid.Health > 0 then
            data.highlight.Enabled = _G.ESPEnabled
            data.infoText:ClearAllChildren()
            if _G.ESPEnabled then
                local humanoid = data.humanoid
                local hpPercent = math.clamp(humanoid.Health / humanoid.MaxHealth, 0, 1)

                local barColor
                if hpPercent > 0.6 then
                    barColor = Color3.fromRGB(0,255,0)
                elseif hpPercent > 0.3 then
                    barColor = Color3.fromRGB(255,255,0)
                else
                    barColor = Color3.fromRGB(255,0,0)
                end

                local hpBg = Instance.new("Frame")
                hpBg.Size = UDim2.new(0, 50, 0, 5)
                hpBg.Position = UDim2.new(0.5, -25, 0, 0)
                hpBg.BackgroundColor3 = Color3.fromRGB(40,40,40)
                hpBg.BorderSizePixel = 0
                hpBg.Parent = data.infoText
                Instance.new("UICorner", hpBg).CornerRadius = UDim.new(0,3)

                local hpBar = Instance.new("Frame")
                hpBar.Size = UDim2.new(hpPercent,0,1,0)
                hpBar.Position = UDim2.new(0,0,0,0)
                hpBar.BackgroundColor3 = barColor
                hpBar.BorderSizePixel = 0
                hpBar.Parent = hpBg
                Instance.new("UICorner", hpBar).CornerRadius = UDim.new(0,3)

                local stroke = Instance.new("UIStroke", hpBg)
                stroke.Thickness = 1
                stroke.Color = Color3.fromRGB(0,0,0)
            end
        end
    end

    -- AimBot
    if _G.AimbotEnabled then
        local target = findTarget()
        if target then
            local camPos = Camera.CFrame.Position
            local targetDir = (target.Position - camPos).Unit
            Camera.CFrame = CFrame.new(camPos, camPos + targetDir)
        end
    end
end)

--====================================================
-- 📌 PARTE 5 – Painel Flutuante SLZXCHEATS
--====================================================
local PlayerGui = localPlayer:WaitForChild("PlayerGui")
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "SLZX_Floating"
screenGui.ResetOnSpawn = false
screenGui.Parent = PlayerGui

-- Ícone abrir painel
local iconButton = Instance.new("ImageButton", screenGui)
iconButton.Size = UDim2.new(0,55,0,55)
iconButton.Position = UDim2.new(0.05,0,0.05,0)
iconButton.Image = "rbxassetid://124886927885636"
iconButton.BackgroundTransparency = 1
iconButton.Active = true
iconButton.Draggable = true
iconButton.Visible = true

-- Painel
local main = Instance.new("Frame", screenGui)
main.Size = UDim2.new(0,280,0,280)
main.Position = UDim2.new(0.5, -140,0.5, -140)
main.BackgroundColor3 = Color3.fromRGB(0,0,0)
main.BackgroundTransparency = 0.8
main.BorderSizePixel = 0
main.Active = true
main.Draggable = true
main.Visible = false
Instance.new("UICorner", main).CornerRadius = UDim.new(0,12)

-- Título
local titleFrame = Instance.new("Frame", main)
titleFrame.Size = UDim2.new(1,0,0,40)
titleFrame.BackgroundTransparency = 1

local titleIcon = Instance.new("ImageLabel", titleFrame)
titleIcon.Size = UDim2.new(0,30,0,30)
titleIcon.Position = UDim2.new(0,10,0,5)
titleIcon.BackgroundTransparency = 1
titleIcon.Image = "rbxassetid://124886927885636"

local titleText = Instance.new("TextLabel", titleFrame)
titleText.Size = UDim2.new(1, -50, 1, 0)
titleText.Position = UDim2.new(0,50,0,0)
titleText.BackgroundTransparency = 1
titleText.Text = "SLZXCHEATS"
titleText.TextColor3 = Color3.fromRGB(255,0,0)
titleText.Font = Enum.Font.GothamBold
titleText.TextSize = 18
titleText.TextXAlignment = Enum.TextXAlignment.Left

-- Nome scripter
local playerLabel = Instance.new("TextLabel", main)
playerLabel.Size = UDim2.new(1,0,0,25)
playerLabel.Position = UDim2.new(0,0,0,50)
playerLabel.BackgroundTransparency = 1
playerLabel.Text = "SCRIPTERO: "..localPlayer.Name
playerLabel.TextColor3 = Color3.fromRGB(255,255,255)
playerLabel.Font = Enum.Font.GothamBold
playerLabel.TextSize = 14
playerLabel.TextXAlignment = Enum.TextXAlignment.Center

-- Cripyting
local cryptoLabel = Instance.new("TextLabel", main)
cryptoLabel.Size = UDim2.new(1, -40,0,20)
cryptoLabel.Position = UDim2.new(0,10,1,-30)
cryptoLabel.BackgroundTransparency = 1
cryptoLabel.Text = "Cripyting: SLZXCHEATS"
cryptoLabel.TextColor3 = Color3.fromRGB(255,255,255)
cryptoLabel.Font = Enum.Font.GothamBold
cryptoLabel.TextSize = 14
cryptoLabel.TextXAlignment = Enum.TextXAlignment.Left

local cryptoIcon = Instance.new("ImageLabel", cryptoLabel)
cryptoIcon.Size = UDim2.new(0,20,0,20)
cryptoIcon.Position = UDim2.new(1, -25,0,0)
cryptoIcon.BackgroundTransparency = 1
cryptoIcon.Image = "rbxassetid://124886927885636"

-- Função toggle
local function createToggle(name, y, callback)
    local btn = Instance.new("TextButton", main)
    btn.Size = UDim2.new(1,-20,0,28)
    btn.Position = UDim2.new(0,10,0,y)
    btn.BackgroundColor3 = Color3.fromRGB(70,70,70)
    btn.Text = name.." ❌"
    btn.TextColor3 = Color3.fromRGB(255,255,255)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 14
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0,6)

    local on = false
    btn.MouseButton1Click:Connect(function()
        on = not on
        TweenService:Create(btn,TweenInfo.new(0.3),{BackgroundColor3 = on and Color3.fromRGB(0,255,0) or Color3.fromRGB(70,70,70)}):Play()
        btn.Text = name.." "..(on and "✅" or "❌")
        callback(on)
    end)
end

-- Toggles
createToggle("AimBot", 100, function(s) _G.AimbotEnabled = s end)
createToggle("ESP Player", 140, function(s) _G.ESPEnabled = s end)
createToggle("Linhas Player", 180, function(s) _G.TracerEnabled = s end)
createToggle("FOV", 220, function(s) _G.ShowFOV = s end)

-- Botões minimizar/fechar
local btnMin = Instance.new("TextButton", main)
btnMin.Size = UDim2.new(0,20,0,20)
btnMin.Position = UDim2.new(1,-50,0,5)
btnMin.Text = "-"
btnMin.Font = Enum.Font.GothamBold
btnMin.TextSize = 18
btnMin.BackgroundColor3 = Color3.fromRGB(255,0,0)
btnMin.TextColor3 = Color3.fromRGB(255,255,255)
Instance.new("UICorner", btnMin).CornerRadius = UDim.new(0,4)

local btnClose = Instance.new("TextButton", main)
btnClose.Size = UDim2.new(0,20,0,20)
btnClose.Position = UDim2.new(1,-25,0,5)
btnClose.Text = "×"
btnClose.Font = Enum.Font.GothamBold
btnClose.TextSize = 18
btnClose.BackgroundColor3 = Color3.fromRGB(255,0,0)
btnClose.TextColor3 = Color3.fromRGB(255,255,255)
Instance.new("UICorner", btnClose).CornerRadius = UDim.new(0,4)

btnMin.MouseButton1Click:Connect(function()
    main.Visible = false
    iconButton.Visible = true
end)
btnClose.MouseButton1Click:Connect(function()
    screenGui:Destroy()
end)
iconButton.MouseButton1Click:Connect(function()
    main.Visible = true
    iconButton.Visible = false
end)

-- Persistência respawn
localPlayer.CharacterAdded:Connect(function()
    wait(0.5)
    if main then main.Visible = true end
    if iconButton then iconButton.Visible = false end
end)
