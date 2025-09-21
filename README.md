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
-- 📌 PARTE 3 – Jogadores ESP + Barra de Vida
--====================================================
local function addESP(player)
    if player == localPlayer or not isEnemy(player) then return end

    local function setupESP(char)
        local humanoid = char:WaitForChild("Humanoid")
        local rootPart = char:WaitForChild("HumanoidRootPart")

        -- Highlight
        local highlight = Instance.new("Highlight")
        highlight.FillTransparency = 1
        highlight.OutlineColor = Color3.fromRGB(255, 0, 0)
        highlight.OutlineTransparency = 0
        highlight.Enabled = false
        highlight.Parent = char

        -- Billboard para HP
        local billboard = Instance.new("BillboardGui")
        billboard.Size = UDim2.new(0, 100, 0, 40)
        billboard.Adornee = rootPart
        billboard.AlwaysOnTop = true
        billboard.Parent = char

        local frame = Instance.new("Frame", billboard)
        frame.Size = UDim2.new(1, 0, 1, 0)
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
    for pl, data in pairs(espData) do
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
    -- FOV Circle
    fovCircle.Radius = _G.FOVSize
    fovCircle.Position = Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2)
    fovCircle.Visible = _G.ShowFOV

    -- Apagar tracers antigos
    for _, line in pairs(tracers) do
        line:Remove()
    end
    tracers = {}

    -- Criar tracers
    if _G.TracerEnabled then
        for pl, data in pairs(espData) do
            if isEnemy(pl) and data.humanoid and data.humanoid.Health > 0 then
                local screenPos, onScreen = Camera:WorldToViewportPoint(data.rootPart.Position)
                if onScreen then
                    local line = Drawing.new("Line")
                    line.From = Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y)
                    line.To = Vector2.new(screenPos.X, screenPos.Y)
                    line.Color = Color3.fromRGB(0,255,0)
                    line.Thickness = 1.5
                    line.Visible = true
                    table.insert(tracers, line)
                end
            end
        end
    end

    -- Atualizar ESP (Highlight + HP Bar)
    for pl, data in pairs(espData) do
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
                hpBg.Position = UDim2.new(0,5,-0.5,0)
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
-- 📌 PARTE 5 – Painel Flutuante SLZXCHEATS (mesmo que o seu)
--====================================================
-- (mantive o painel igual, só alterei a lógica interna acima)
