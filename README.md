-- ╔══════════════════════════════════════════════════════════════╗
-- ║         KAUAN XIT  ·  SISTEMA DE KEY ONLINE v2.0            ║
-- ║         Keys validadas em servidor real  |  Delta Executor   ║
-- ╚══════════════════════════════════════════════════════════════╝

-- ► COLOQUE AQUI A URL DO SEU SERVIDOR (sem barra no final)
local SERVER_URL   = "https://key-system2-3.onrender.com"
local LINK_DISCORD = "https://discord.gg/seulink"
local ARQUIVO_KEY  = "kx_key_salva.txt"

local key_CoreGui    = game:GetService("CoreGui")
local key_Players    = game:GetService("Players")
local key_TweenService = game:GetService("TweenService")

-- ══════════════════════════════════════════════════════════════
--  HTTP HELPER  (compatível com Delta e outros executores)
-- ══════════════════════════════════════════════════════════════
local function HttpPost(endpoint, bodyTable)
    local url  = SERVER_URL .. endpoint
    local body = game:GetService("HttpService"):JSONEncode(bodyTable)
    local headers = {["Content-Type"] = "application/json"}

    local ok, response = pcall(function()
        -- Tenta cada método que o executor pode ter
        if syn and syn.request then
            return syn.request({Url=url, Method="POST", Headers=headers, Body=body})
        elseif http_request then
            return http_request({Url=url, Method="POST", Headers=headers, Body=body})
        elseif request then
            return request({Url=url, Method="POST", Headers=headers, Body=body})
        elseif fluxus and fluxus.request then
            return fluxus.request({Url=url, Method="POST", Headers=headers, Body=body})
        else
            error("Executor sem suporte a HTTP!")
        end
    end)

    if not ok then return nil, "Sem conexão com o servidor!" end

    local parsed
    local ok2, err = pcall(function()
        parsed = game:GetService("HttpService"):JSONDecode(response.Body)
    end)
    if not ok2 then return nil, "Resposta inválida do servidor!" end
    return parsed, nil
end

-- ══════════════════════════════════════════════════════════════
--  VERIFICAÇÃO ONLINE  (chama /validate no servidor)
-- ══════════════════════════════════════════════════════════════

-- Pega o UserId da conta para travar a key nela
local _userId = tostring(game:GetService("Players").LocalPlayer.UserId)

-- Salvar/ler key no celular com múltiplos métodos
local function SalvarKey(key)
    pcall(function() writefile(ARQUIVO_KEY, key) end)
end
local function LerKeySalva()
    local k = ""
    pcall(function()
        if isfile(ARQUIVO_KEY) then
            k = readfile(ARQUIVO_KEY)
        end
    end)
    return string.gsub(k, "%s+", "")
end

local function VerificarKeyOnline(key)
    local data, err = HttpPost("/validate", {key = key, userId = _userId})
    if not data then
        return false, "❌ " .. (err or "Erro de conexão!")
    end
    if data.valid then
        -- expiresAt vem em ms do servidor → converte para segundos (os.time())
        local expSec = math.floor((data.expiresAt or 0) / 1000)
        return true, data.message or "Key válida!", expSec
    else
        return false, data.message or "Key inválida!"
    end
end

local function CarregarScriptPrincipal()
    print("✅ Key verificada. Iniciando Kauan Xit...")
    
-- ╔══════════════════════════════════════════════════════════════╗
-- ║         KAUAN XIT - Campo de Armas FFA Script              ║
-- ║         Compatible: Delta Executor | Version 2.0             ║
-- ╚══════════════════════════════════════════════════════════════╝

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local Workspace = game:GetService("Workspace")
local HttpService = game:GetService("HttpService")

local LocalPlayer = Players.LocalPlayer
local Camera = Workspace.CurrentCamera
local Mouse = LocalPlayer:GetMouse()

-- ══════════════════════════════════════════════
--              STATE / CONFIG
-- ══════════════════════════════════════════════
local Config = {
    ESP = {
        Enabled = false,
        Color = Color3.fromRGB(255, 50, 50),
        ShowName = true,
        ShowHealth = true,
        ShowBox = true,
        ShowDistance = true,
        ShowLine = false,
        ShowHologram = false,
    },
    Aimbot = {
        Enabled = false,
        Smoothness = 0.15,
        FOV = 150,
        Target = nil,
        OnShoot = true,   -- só mira ao atirar
        IsShooting = false,
        MaxDistance = 80, -- distância máxima em studs para ativar o aimbot
        RequireLOS = true, -- só mira se o inimigo estiver visível (sem parede)
    },
    HumanAim = {
        -- Mira natural: acelera ao chegar no alvo + micro-tremor humano
        Enabled   = false,  -- ativa ao atirar automaticamente
        Speed     = 0.07,   -- velocidade base (0.03 lento ~ 0.15 rápido)
        JitterAmt = 0.006,  -- tremor micro (0 = sem tremor, 0.01 = notável)
        _phase    = 0,      -- fase interna do tremor
    },
    -- ═══════════════════════════════════════════
    --   NOVAS OPÇÕES v3.0
    -- ═══════════════════════════════════════════
    Noclip = { Enabled = false },
    JumpPower = { Enabled = false, Value = 120 },
    InfiniteJump = { Enabled = false },
    AutoSprint = { Enabled = false, Value = 24 },
    AntiRagdoll = { Enabled = false },
    NoFallDamage = { Enabled = false },
    FullBright = { Enabled = false, Level = 3 },
    CameraFOV = { Enabled = false, Value = 90 },
    CameraZoom = { Enabled = false, Value = 5 },
    CustomCrosshair = {
        Enabled = false,
        Size    = 10,
        Gap     = 3,
        Color   = Color3.fromRGB(255, 50, 50),
    },
    HitMarker = { Enabled = false, _timer = 0 },
    KillCounter = { Enabled = false, Count = 0 },
    FPSDisplay = { Enabled = false, _frames = 0, _timer = 0, _val = 0 },
    PingDisplay = { Enabled = false },
    AntiAFK = { Enabled = false },
    RainbowESP = { Enabled = false, _hue = 0 },
    Gravity = { Enabled = false, Value = 20 },
    AutoRespawn = { Enabled = false },
    TeleportNearest = { Enabled = false },
    SpeedBoost = { Enabled = false, Value = 5 }, -- boost temporário (segurar)
    Wallhack2D = { Enabled = false },            -- contorno 2D nos inimigos
    PlayerSize = { Enabled = false, Value = 150 }, -- % do tamanho normal
    FOVCircle = {
        Enabled = false,
        Radius = 150,
        Color = Color3.fromRGB(255, 50, 50),
        Thickness = 1.5,
    },
    Fly = {
        Enabled = false,
        Speed = 50,
    },
    -- ═══════════════════════════════════════════
    --   FUN / EXTRAS v4.0
    -- ═══════════════════════════════════════════
    Spin = { Enabled = false, Speed = 5 },
    Invisible = { Enabled = false },
    BigHead = { Enabled = false, Scale = 3 },
    RainbowChar = { Enabled = false, _hue = 0 },
    TrailFX = { Enabled = false },
    FreezeEnemies = { Enabled = false },
    GhostClone = { Enabled = false },
    NightVision = { Enabled = false },
    DiscoMode = { Enabled = false, _hue = 0 },
    NameTag = { Enabled = false, Text = "KAUAN XIT" },
    BackgroundMode = { Enabled = false },
    Speed = {
        Enabled = false,
        Value = 25,
    },
    InfiniteAmmo = {
        Enabled = false,
    },
    NoReload = {
        Enabled = false,
    },
    FastReload = {
        Enabled = false,
        Speed = 3, -- divisor: reloadTime / Speed
        OriginalTimes = {},
    },
    FastShoot = {
        Enabled = false,
        Multiplier = 5,
    },
    InfiniteHealth = {
        Enabled = false,
    },
    InfiniteHeadshot = {
        Enabled = false,
    },
    Optimization = {
        -- Toggles individuais
        Shadows       = false,
        Particles     = false,
        Skybox        = false,
        LOD           = false,
        Textures      = false,
        PostFX        = false,
        FPSCap        = false,
        DecalHide     = false,
        AntiAliasOff  = false,
        -- Valores / originais
        FPSCapValue        = 60,
        ShadowsOriginal    = nil,
        RenderDistOrig     = nil,
        TechOriginal       = nil,
        QualityOriginal    = nil,
        FogOriginal        = nil,
        AmbientOriginal    = nil,
        OutAmbientOriginal = nil,
    },
}

-- ══════════════════════════════════════════════
--              UTILITY FUNCTIONS
-- ══════════════════════════════════════════════
local function IsAlive(player)
    local char = player.Character
    if not char then return false end
    local hum = char:FindFirstChildOfClass("Humanoid")
    return hum and hum.Health > 0
end

local function GetCharacter(player)
    return player.Character
end

local function WorldToViewport(position)
    local screenPos, onScreen = Camera:WorldToViewportPoint(position)
    return Vector2.new(screenPos.X, screenPos.Y), onScreen, screenPos.Z
end

-- ══════════════════════════════════════════════
--              ESP SYSTEM
-- ══════════════════════════════════════════════
local ESPFolder = {}

local function CreateESP(player)
    if player == LocalPlayer then return end
    local esp = {}

    -- Billboard (Name + HP)
    local billboard = Instance.new("BillboardGui")
    billboard.Name = "KX_ESP_Billboard"
    billboard.AlwaysOnTop = true
    billboard.Size = UDim2.new(0, 200, 0, 60)
    billboard.StudsOffset = Vector3.new(0, 3.2, 0)

    local nameLabel = Instance.new("TextLabel", billboard)
    nameLabel.Size = UDim2.new(1, 0, 0.5, 0)
    nameLabel.BackgroundTransparency = 1
    nameLabel.Font = Enum.Font.GothamBold
    nameLabel.TextSize = 13
    nameLabel.TextStrokeTransparency = 0
    nameLabel.TextStrokeColor3 = Color3.new(0, 0, 0)
    nameLabel.Text = player.Name

    local hpLabel = Instance.new("TextLabel", billboard)
    hpLabel.Size = UDim2.new(1, 0, 0.5, 0)
    hpLabel.Position = UDim2.new(0, 0, 0.5, 0)
    hpLabel.BackgroundTransparency = 1
    hpLabel.Font = Enum.Font.Gotham
    hpLabel.TextSize = 11
    hpLabel.TextStrokeTransparency = 0
    hpLabel.TextStrokeColor3 = Color3.new(0, 0, 0)

    -- Box (SelectionBox)
    local selectionBox = Instance.new("SelectionBox")
    selectionBox.LineThickness = 0.04
    selectionBox.SurfaceTransparency = 0.88
    selectionBox.Name = "KX_ESP_Box"

    esp.Billboard = billboard
    esp.NameLabel = nameLabel
    esp.HPLabel = hpLabel
    esp.Box = selectionBox
    ESPFolder[player] = esp

    local function UpdateESP()
        local char = player.Character
        if not char or not Config.ESP.Enabled then
            billboard.Parent = nil
            selectionBox.Parent = nil
            return
        end

        local hum = char:FindFirstChildOfClass("Humanoid")
        local root = char:FindFirstChild("HumanoidRootPart")
        if not root or not hum then return end

        local color = Config.ESP.Color
        nameLabel.TextColor3 = color
        hpLabel.TextColor3 = Color3.fromRGB(100, 255, 100)
        selectionBox.Color3 = color
        selectionBox.SurfaceColor3 = color

        if Config.ESP.ShowName then
            nameLabel.Text = "⚡ " .. player.Name
            nameLabel.Visible = true
        else
            nameLabel.Visible = false
        end

        if Config.ESP.ShowHealth then
            local hp = math.floor(hum.Health)
            local maxHp = math.floor(hum.MaxHealth)
            hpLabel.Text = "❤ " .. hp .. "/" .. maxHp
            hpLabel.Visible = true
        else
            hpLabel.Visible = false
        end

        billboard.Adornee = root
        billboard.Parent = root

        if Config.ESP.ShowBox then
            selectionBox.Adornee = char
            selectionBox.Parent = Workspace
        else
            selectionBox.Parent = nil
        end
    end

    RunService.Heartbeat:Connect(UpdateESP)
end

local function RemoveESP(player)
    if ESPFolder[player] then
        local esp = ESPFolder[player]
        if esp.Billboard then esp.Billboard:Destroy() end
        if esp.Box then esp.Box:Destroy() end
        ESPFolder[player] = nil
    end
end

local function ToggleESP(state)
    Config.ESP.Enabled = state
    if state then
        for _, p in ipairs(Players:GetPlayers()) do
            if p ~= LocalPlayer then CreateESP(p) end
        end
    else
        for _, p in ipairs(Players:GetPlayers()) do
            RemoveESP(p)
        end
    end
end

Players.PlayerAdded:Connect(function(p)
    if Config.ESP.Enabled then CreateESP(p) end
end)
Players.PlayerRemoving:Connect(RemoveESP)

-- ══════════════════════════════════════════════
--              LINE ESP (Drawing API)
-- ══════════════════════════════════════════════
local LineESPLines = {}

local function RemoveLine(player)
    if LineESPLines[player] then
        LineESPLines[player]:Remove()
        LineESPLines[player] = nil
    end
end

RunService.RenderStepped:Connect(function()
    local viewportSize = Camera.ViewportSize
    local origin = Vector2.new(viewportSize.X / 2, 0)  -- topo da tela

    for _, player in ipairs(Players:GetPlayers()) do
        if player == LocalPlayer then continue end

        if not LineESPLines[player] then
            local line = Drawing.new("Line")
            line.Visible = false
            line.Thickness = 1.5
            line.Transparency = 1
            line.Color = Config.ESP.Color
            LineESPLines[player] = line
        end

        local line = LineESPLines[player]

        if not Config.ESP.Enabled or not Config.ESP.ShowLine or not IsAlive(player) then
            line.Visible = false
            continue
        end

        local char = player.Character
        local root = char and char:FindFirstChild("HumanoidRootPart")
        if not root then
            line.Visible = false
            continue
        end

        local screenPos, onScreen = WorldToViewport(root.Position)
        if not onScreen then
            line.Visible = false
            continue
        end

        local myRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
        local dist = myRoot and (root.Position - myRoot.Position).Magnitude or 999
        local alpha = math.clamp(1 - (dist / 600), 0.25, 1)

        line.From = origin
        line.To = screenPos
        line.Color = Config.ESP.Color
        line.Transparency = alpha
        line.Thickness = 1.5
        line.Visible = true
    end

    for player, line in pairs(LineESPLines) do
        if not player or not player.Parent then
            pcall(function() line:Remove() end)
            LineESPLines[player] = nil
        end
    end
end)

Players.PlayerRemoving:Connect(RemoveLine)

-- ══════════════════════════════════════════════
--         HOLOGRAM ESP (Drawing API 3D)
-- ══════════════════════════════════════════════
local HologramData = {}

local function RemoveHologram(player)
    if HologramData[player] then
        for _, obj in pairs(HologramData[player]) do
            pcall(function() obj:Remove() end)
        end
        HologramData[player] = nil
    end
end

RunService.RenderStepped:Connect(function()
    for _, player in ipairs(Players:GetPlayers()) do
        if player == LocalPlayer then continue end

        if not Config.ESP.Enabled or not Config.ESP.ShowHologram then
            RemoveHologram(player)
            continue
        end

        if not IsAlive(player) then
            RemoveHologram(player)
            continue
        end

        local char = player.Character
        local root = char and char:FindFirstChild("HumanoidRootPart")
        local head = char and char:FindFirstChild("Head")
        local hum  = char and char:FindFirstChildOfClass("Humanoid")
        if not root or not head or not hum then
            RemoveHologram(player)
            continue
        end

        local color = Config.ESP.Color
        local r, g, b = color.R, color.G, color.B
        local glowColor = Color3.fromRGB(
            math.clamp(r*255 + 60, 0, 255),
            math.clamp(g*255 + 60, 0, 255),
            math.clamp(b*255 + 60, 0, 255)
        )

        -- Inicializa linhas do holograma se necessário
        if not HologramData[player] then
            HologramData[player] = {}
            -- 8 linhas para o "esqueleto holográfico" + círculo de base
            for i = 1, 12 do
                local line = Drawing.new("Line")
                line.Visible = false
                line.Thickness = 1.2
                line.Transparency = 0.85
                line.Color = color
                table.insert(HologramData[player], line)
            end
            -- Texto de nome flutuante
            local nameText = Drawing.new("Text")
            nameText.Visible = false
            nameText.Size = 14
            nameText.Font = Drawing.Fonts.UI
            nameText.Color = color
            nameText.Outline = true
            nameText.OutlineColor = Color3.new(0,0,0)
            nameText.Center = true
            table.insert(HologramData[player], nameText)
            -- Texto de HP
            local hpText = Drawing.new("Text")
            hpText.Visible = false
            hpText.Size = 12
            hpText.Font = Drawing.Fonts.UI
            hpText.Color = Color3.fromRGB(100, 255, 100)
            hpText.Outline = true
            hpText.OutlineColor = Color3.new(0,0,0)
            hpText.Center = true
            table.insert(HologramData[player], hpText)
        end

        local lines   = HologramData[player]
        local nameObj = lines[13]
        local hpObj   = lines[14]

        -- Pontos do corpo 3D
        local rootPos  = root.Position
        local headPos  = head.Position
        local torsoTop = rootPos + Vector3.new(0, 1.5, 0)
        local torsoBot = rootPos - Vector3.new(0, 1.5, 0)
        local leftSho  = rootPos + Vector3.new(-1.5, 1, 0)
        local rightSho = rootPos + Vector3.new( 1.5, 1, 0)
        local leftHip  = rootPos + Vector3.new(-0.7, -1.5, 0)
        local rightHip = rootPos + Vector3.new( 0.7, -1.5, 0)
        local leftFoot = rootPos + Vector3.new(-0.7, -3.2, 0)
        local rightFoot= rootPos + Vector3.new( 0.7, -3.2, 0)

        -- Projeta pontos na tela
        local function P(v3)
            local sp, on = WorldToViewport(v3)
            return sp, on
        end

        local pts = {
            P(headPos),     -- 1 cabeça topo
            P(torsoTop),    -- 2 pescoço
            P(torsoBot),    -- 3 cintura
            P(leftSho),     -- 4 ombro esq
            P(rightSho),    -- 5 ombro dir
            P(leftHip),     -- 6 quadril esq
            P(rightHip),    -- 7 quadril dir
            P(leftFoot),    -- 8 pé esq
            P(rightFoot),   -- 9 pé dir
        }
        local _, onScreen = WorldToViewport(rootPos)

        if not onScreen then
            for _, l in pairs(lines) do pcall(function() l.Visible = false end) end
            continue
        end

        -- Distância para fade
        local myRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
        local dist = myRoot and (rootPos - myRoot.Position).Magnitude or 999
        local alpha = math.clamp(1 - (dist / 500), 0.3, 1)

        -- Atualiza cor
        for _, l in pairs(lines) do
            pcall(function()
                l.Color = color
                l.Transparency = alpha
            end)
        end

        -- Conexões do esqueleto:
        local connections = {
            {1, 2}, {2, 4}, {2, 5}, {2, 3},
            {3, 6}, {3, 7}, {6, 8}, {7, 9},
        }

        for i, conn in ipairs(connections) do
            local l = lines[i]
            if l and pts[conn[1]] and pts[conn[2]] then
                l.From = pts[conn[1]]
                l.To   = pts[conn[2]]
                l.Visible = true
            end
        end

        -- Halo circular ao redor da cabeça
        local headSP = pts[1]
        local haloR = 14
        local haloSegs = {{0,90},{90,180},{180,270},{270,360}}
        for i, seg in ipairs(haloSegs) do
            local l = lines[8 + i]
            if l then
                local a1 = math.rad(seg[1])
                local a2 = math.rad(seg[2])
                l.From = headSP + Vector2.new(math.cos(a1)*haloR, math.sin(a1)*haloR)
                l.To   = headSP + Vector2.new(math.cos(a2)*haloR, math.sin(a2)*haloR)
                l.Color = glowColor
                l.Thickness = 1
                l.Visible = true
            end
        end

        if nameObj then
            local nameSP = pts[1]
            nameObj.Position = nameSP - Vector2.new(0, 22)
            nameObj.Text = "⚡ " .. player.Name
            nameObj.Color = color
            nameObj.Visible = true
        end

        if hpObj then
            local nameSP = pts[1]
            local hp    = math.floor(hum.Health)
            local maxHp = math.floor(hum.MaxHealth)
            local hpPct = hum.Health / hum.MaxHealth
            local hpColor = Color3.fromRGB(
                math.floor(255 * (1 - hpPct)),
                math.floor(255 * hpPct),
                50
            )
            hpObj.Position = nameSP - Vector2.new(0, 8)
            hpObj.Text = "❤ " .. hp .. "/" .. maxHp
            hpObj.Color = hpColor
            hpObj.Visible = true
        end
    end

    for player, _ in pairs(HologramData) do
        if not player or not player.Parent then
            RemoveHologram(player)
        end
    end
end)

Players.PlayerRemoving:Connect(RemoveHologram)

-- ══════════════════════════════════════════════
--         AIMBOT SYSTEM v2 — 100% PRECISÃO
-- ══════════════════════════════════════════════
local AimbotCache = {
    lastPos  = nil,
    lastTime = 0,
    velocity = Vector3.new(0,0,0),
}

local function HasLineOfSight(toPos, targetChar)
    local fromPos = Camera.CFrame.Position
    local direction = toPos - fromPos

    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude

    local exclude = { targetChar }
    local myChar = LocalPlayer.Character
    if myChar then table.insert(exclude, myChar) end
    params.FilterDescendantsInstances = exclude

    local result = Workspace:Raycast(fromPos, direction, params)
    return result == nil
end

local function GetClosestPlayer()
    local closest     = nil
    local closestDist = Config.Aimbot.FOV
    local center      = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
    local myRoot      = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")

    for _, player in ipairs(Players:GetPlayers()) do
        if player == LocalPlayer then continue end
        if not IsAlive(player) then continue end

        local char = player.Character
        local part = char and (char:FindFirstChild("Head") or char:FindFirstChild("HumanoidRootPart"))
        if not part then continue end

        if myRoot then
            local worldDist = (part.Position - myRoot.Position).Magnitude
            if worldDist > Config.Aimbot.MaxDistance then continue end
        end

        if Config.Aimbot.RequireLOS then
            if not HasLineOfSight(part.Position, char) then continue end
        end

        local screenPos, onScreen = WorldToViewport(part.Position)
        if not onScreen then continue end

        local dist = (screenPos - center).Magnitude
        if dist < closestDist then
            closestDist = dist
            closest     = part
        end
    end
    return closest
end

local FOVCircleDraw = Drawing.new("Circle")
FOVCircleDraw.Visible    = false
FOVCircleDraw.Thickness  = 1.5
FOVCircleDraw.Filled     = false
FOVCircleDraw.NumSides   = 64
FOVCircleDraw.Color      = Color3.fromRGB(255, 50, 50)

local AimbotDot = Drawing.new("Circle")
AimbotDot.Visible   = false
AimbotDot.Thickness = 1
AimbotDot.Radius    = 4
AimbotDot.Filled    = true
AimbotDot.NumSides  = 16
AimbotDot.Color     = Color3.fromRGB(255, 50, 50)

local isShooting = false
UserInputService.InputBegan:Connect(function(input, gpe)
    if not gpe then
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
            isShooting = true
        end
    end
end)
UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        isShooting = false
    end
end)

RunService.RenderStepped:Connect(function(dt)
    local center = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)

    if Config.FOVCircle.Enabled then
        FOVCircleDraw.Visible   = true
        FOVCircleDraw.Position  = center
        FOVCircleDraw.Radius    = Config.FOVCircle.Radius
        FOVCircleDraw.Color     = Config.FOVCircle.Color
        FOVCircleDraw.Thickness = Config.FOVCircle.Thickness
    else
        FOVCircleDraw.Visible = false
    end

    if not Config.Aimbot.Enabled then
        AimbotDot.Visible = false
        return
    end

    if Config.Aimbot.OnShoot and not isShooting then
        AimbotDot.Visible = false
        return
    end

    local target = GetClosestPlayer()
    if not target then
        AimbotDot.Visible = false
        AimbotCache.lastPos = nil
        return
    end

    local now     = tick()
    local rawPos  = target.Position
    local predPos = rawPos

    if AimbotCache.lastPos and AimbotCache.lastTarget == target then
        local elapsed  = now - AimbotCache.lastTime
        if elapsed > 0 and elapsed < 0.2 then
            local rawVel = (rawPos - AimbotCache.lastPos) / elapsed
            AimbotCache.velocity = AimbotCache.velocity:Lerp(rawVel, 0.35)
            local camDist   = (Camera.CFrame.Position - rawPos).Magnitude
            local travelTime = math.clamp(camDist / 300, 0, 0.15) 
            predPos = rawPos + AimbotCache.velocity * travelTime
        end
    end

    AimbotCache.lastPos    = rawPos
    AimbotCache.lastTime   = now
    AimbotCache.lastTarget = target

    local smooth    = math.clamp(Config.Aimbot.Smoothness, 0.01, 1.0)
    local camPos    = Camera.CFrame.Position
    local targetCF  = CFrame.lookAt(camPos, predPos)

    local alpha     = 1 - (smooth ^ (dt * 60))
    Camera.CFrame   = Camera.CFrame:Lerp(targetCF, alpha)

    local screenPos, onScreen = WorldToViewport(rawPos)
    if onScreen then
        AimbotDot.Position = screenPos
        AimbotDot.Visible  = true
    else
        AimbotDot.Visible = false
    end
end)

-- ══════════════════════════════════════════════
--     HUMAN AIM 
-- ══════════════════════════════════════════════
RunService.RenderStepped:Connect(function(dt)
    if not Config.HumanAim.Enabled then return end
    if not isShooting then return end

    local ha      = Config.HumanAim
    local target  = GetClosestPlayer()
    if not target then return end

    local camPos  = Camera.CFrame.Position
    local rawPos  = target.Position
    local toTarget  = (rawPos - camPos).Unit
    local camLook   = Camera.CFrame.LookVector
    local angleDiff = math.acos(math.clamp(camLook:Dot(toTarget), -1, 1))

    local anglePct    = math.clamp(angleDiff / math.rad(20), 0, 1)
    local dynamicAlpha = ha.Speed + (1 - anglePct) * ha.Speed * 4
    dynamicAlpha = math.clamp(dynamicAlpha * (dt * 60), 0, 1)

    ha._phase = ha._phase + dt * 14
    local jitterScale = ha.JitterAmt * math.clamp(angleDiff / math.rad(5), 0, 1)
    local jitter = Vector3.new(
        math.sin(ha._phase * 1.7) * jitterScale,
        math.cos(ha._phase * 2.3) * jitterScale,
        0
    )

    local aimPos   = rawPos + jitter
    local targetCF = CFrame.lookAt(camPos, aimPos)
    Camera.CFrame  = Camera.CFrame:Lerp(targetCF, dynamicAlpha)
end)

-- ══════════════════════════════════════════════
--      NOVAS FEATURES v3.0 
-- ══════════════════════════════════════════════

local NoclipConn = nil
local function ToggleNoclip(state)
    Config.Noclip.Enabled = state
    if state then
        NoclipConn = RunService.Stepped:Connect(function()
            local char = LocalPlayer.Character
            if not char then return end
            for _, v in ipairs(char:GetDescendants()) do
                if v:IsA("BasePart") then
                    v.CanCollide = false
                end
            end
        end)
    else
        if NoclipConn then NoclipConn:Disconnect() NoclipConn = nil end
        pcall(function()
            local char = LocalPlayer.Character
            if not char then return end
            for _, v in ipairs(char:GetDescendants()) do
                if v:IsA("BasePart") then v.CanCollide = true end
            end
        end)
    end
end

local function ApplyJumpPower()
    local char = LocalPlayer.Character
    local hum  = char and char:FindFirstChildOfClass("Humanoid")
    if hum then
        hum.JumpPower = Config.JumpPower.Enabled and Config.JumpPower.Value or 50
    end
end

local InfJumpConn = nil
local function ToggleInfiniteJump(state)
    Config.InfiniteJump.Enabled = state
    if InfJumpConn then InfJumpConn:Disconnect() InfJumpConn = nil end
    if state then
        InfJumpConn = UserInputService.JumpRequest:Connect(function()
            local char = LocalPlayer.Character
            local hum  = char and char:FindFirstChildOfClass("Humanoid")
            if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
        end)
    end
end

local AutoSprintConn = nil
local function ToggleAutoSprint(state)
    Config.AutoSprint.Enabled = state
    if AutoSprintConn then AutoSprintConn:Disconnect() AutoSprintConn = nil end
    if state then
        AutoSprintConn = RunService.Heartbeat:Connect(function()
            if Config.Speed.Enabled then return end
            local char = LocalPlayer.Character
            local hum  = char and char:FindFirstChildOfClass("Humanoid")
            if hum then hum.WalkSpeed = Config.AutoSprint.Value end
        end)
    else
        local char = LocalPlayer.Character
        local hum  = char and char:FindFirstChildOfClass("Humanoid")
        if hum then hum.WalkSpeed = 16 end
    end
end

local AntiRagdollConn = nil
local function ToggleAntiRagdoll(state)
    Config.AntiRagdoll.Enabled = state
    if AntiRagdollConn then AntiRagdollConn:Disconnect() AntiRagdollConn = nil end
    if state then
        AntiRagdollConn = RunService.Heartbeat:Connect(function()
            local char = LocalPlayer.Character
            if not char then return end
            local hum = char:FindFirstChildOfClass("Humanoid")
            if hum then
                if hum:GetState() == Enum.HumanoidStateType.Ragdoll
                or hum:GetState() == Enum.HumanoidStateType.FallingDown then
                    hum:ChangeState(Enum.HumanoidStateType.GettingUp)
                end
            end
            for _, v in ipairs(char:GetDescendants()) do
                if v:IsA("BallSocketConstraint") or v:IsA("HingeConstraint") then
                    pcall(function() v.Enabled = false end)
                end
            end
        end)
    else
        if AntiRagdollConn then AntiRagdollConn:Disconnect() AntiRagdollConn = nil end
    end
end

local NoFallConn = nil
local function ToggleNoFallDamage(state)
    Config.NoFallDamage.Enabled = state
    if NoFallConn then NoFallConn:Disconnect() NoFallConn = nil end
    if state then
        NoFallConn = RunService.Heartbeat:Connect(function()
            local char = LocalPlayer.Character
            local hum  = char and char:FindFirstChildOfClass("Humanoid")
            if hum then
                pcall(function()
                    hum:SetStateEnabled(Enum.HumanoidStateType.FallingDown, false)
                end)
            end
        end)
    else
        local char = LocalPlayer.Character
        local hum  = char and char:FindFirstChildOfClass("Humanoid")
        if hum then
            pcall(function()
                hum:SetStateEnabled(Enum.HumanoidStateType.FallingDown, true)
            end)
        end
    end
end

local _fbOrig = {}
local function ToggleFullBright(state)
    Config.FullBright.Enabled = state
    local L = game:GetService("Lighting")
    if state then
        _fbOrig.Ambient         = L.Ambient
        _fbOrig.OutdoorAmbient  = L.OutdoorAmbient
        _fbOrig.Brightness      = L.Brightness
        _fbOrig.ClockTime       = L.ClockTime
        L.Ambient        = Color3.fromRGB(178, 178, 178)
        L.OutdoorAmbient = Color3.fromRGB(178, 178, 178)
        L.Brightness     = Config.FullBright.Level
        L.ClockTime      = 14
        for _, v in ipairs(L:GetChildren()) do
            if v:IsA("BlurEffect") or v:IsA("ColorCorrectionEffect")
            or v:IsA("SunRaysEffect") or v:IsA("DepthOfFieldEffect") then
                pcall(function() v.Enabled = false end)
            end
        end
    else
        if _fbOrig.Ambient then
            L.Ambient        = _fbOrig.Ambient
            L.OutdoorAmbient = _fbOrig.OutdoorAmbient
            L.Brightness     = _fbOrig.Brightness
            L.ClockTime      = _fbOrig.ClockTime
        end
        for _, v in ipairs(L:GetChildren()) do
            pcall(function() v.Enabled = true end)
        end
    end
end

local _origFOV = nil
local function ApplyCameraFOV()
    if Config.CameraFOV.Enabled then
        if not _origFOV then _origFOV = Camera.FieldOfView end
        Camera.FieldOfView = Config.CameraFOV.Value
    else
        if _origFOV then Camera.FieldOfView = _origFOV end
    end
end

local function ApplyCameraZoom()
    if Config.CameraZoom.Enabled then
        LocalPlayer.CameraMinZoomDistance = Config.CameraZoom.Value
        LocalPlayer.CameraMaxZoomDistance = Config.CameraZoom.Value
    else
        LocalPlayer.CameraMinZoomDistance = 0.5
        LocalPlayer.CameraMaxZoomDistance = 400
    end
end

local CHLines = {}
local CHDot   = Drawing.new("Circle")
CHDot.Filled = true
CHDot.Radius = 2
CHDot.Visible = false

for i = 1, 4 do
    local l = Drawing.new("Line")
    l.Visible   = false
    l.Thickness = 2
    l.Color     = Color3.fromRGB(255, 50, 50)
    table.insert(CHLines, l)
end

RunService.RenderStepped:Connect(function()
    local show = Config.CustomCrosshair.Enabled
    local c    = Config.CustomCrosshair.Color
    local s    = Config.CustomCrosshair.Size
    local g    = Config.CustomCrosshair.Gap
    local cx   = Camera.ViewportSize.X / 2
    local cy   = Camera.ViewportSize.Y / 2
    local ctr  = Vector2.new(cx, cy)

    if CHLines[1] then
        CHLines[1].From    = ctr - Vector2.new(0, g + s)
        CHLines[1].To      = ctr - Vector2.new(0, g)
        CHLines[1].Color   = c
        CHLines[1].Visible = show
    end
    if CHLines[2] then
        CHLines[2].From    = ctr + Vector2.new(0, g)
        CHLines[2].To      = ctr + Vector2.new(0, g + s)
        CHLines[2].Color   = c
        CHLines[2].Visible = show
    end
    if CHLines[3] then
        CHLines[3].From    = ctr - Vector2.new(g + s, 0)
        CHLines[3].To      = ctr - Vector2.new(g, 0)
        CHLines[3].Color   = c
        CHLines[3].Visible = show
    end
    if CHLines[4] then
        CHLines[4].From    = ctr + Vector2.new(g, 0)
        CHLines[4].To      = ctr + Vector2.new(g + s, 0)
        CHLines[4].Color   = c
        CHLines[4].Visible = show
    end
    CHDot.Position = ctr
    CHDot.Color    = c
    CHDot.Visible  = show
end)

local HMLines = {}
for i = 1, 4 do
    local l = Drawing.new("Line")
    l.Visible   = false
    l.Thickness = 2
    l.Color     = Color3.fromRGB(255, 255, 255)
    table.insert(HMLines, l)
end

local function ShowHitMarker()
    Config.HitMarker._timer = 0.35
end

local function HookHitmarkerOnChar(char)
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum then return end
    local prevHP = hum.Health
    hum.HealthChanged:Connect(function(newHP)
        if not Config.HitMarker.Enabled then prevHP = newHP return end
        if newHP < prevHP then ShowHitMarker() end
        prevHP = newHP
    end)
end

for _, p in ipairs(Players:GetPlayers()) do
    if p ~= LocalPlayer and p.Character then
        HookHitmarkerOnChar(p.Character)
    end
    p.CharacterAdded:Connect(function(char)
        task.wait(0.1)
        HookHitmarkerOnChar(char)
    end)
end
Players.PlayerAdded:Connect(function(p)
    p.CharacterAdded:Connect(function(char)
        task.wait(0.1)
        HookHitmarkerOnChar(char)
    end)
end)

RunService.RenderStepped:Connect(function(dt)
    local t = Config.HitMarker._timer
    if t <= 0 or not Config.HitMarker.Enabled then
        for _, l in ipairs(HMLines) do l.Visible = false end
        return
    end
    Config.HitMarker._timer = t - dt
    local cx = Camera.ViewportSize.X / 2
    local cy = Camera.ViewportSize.Y / 2
    local r  = 12
    local alpha = t / 0.35
    local col   = Color3.fromRGB(255, math.floor(255*(1-alpha)), 0)
    local positions = {
        {Vector2.new(cx-r, cy-r), Vector2.new(cx-r/2, cy-r/2)},
        {Vector2.new(cx+r, cy-r), Vector2.new(cx+r/2, cy-r/2)},
        {Vector2.new(cx-r, cy+r), Vector2.new(cx-r/2, cy+r/2)},
        {Vector2.new(cx+r, cy+r), Vector2.new(cx+r/2, cy+r/2)},
    }
    for i, pos in ipairs(positions) do
        if HMLines[i] then
            HMLines[i].From    = pos[1]
            HMLines[i].To      = pos[2]
            HMLines[i].Color   = col
            HMLines[i].Thickness = 2
            HMLines[i].Visible = true
        end
    end
end)

local KillLabel = Drawing.new("Text")
KillLabel.Visible      = false
KillLabel.Size         = 18
KillLabel.Font         = Drawing.Fonts.UI
KillLabel.Color        = Color3.fromRGB(255, 50, 50)
KillLabel.Outline      = true
KillLabel.OutlineColor = Color3.new(0, 0, 0)

local function HookKillOnChar(char)
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum then return end
    hum.Died:Connect(function()
        if not Config.KillCounter.Enabled then return end
        Config.KillCounter.Count = Config.KillCounter.Count + 1
    end)
end

for _, p in ipairs(Players:GetPlayers()) do
    if p ~= LocalPlayer and p.Character then HookKillOnChar(p.Character) end
    p.CharacterAdded:Connect(function(char)
        task.wait(0.1)
        if p ~= LocalPlayer then HookKillOnChar(char) end
    end)
end
Players.PlayerAdded:Connect(function(p)
    p.CharacterAdded:Connect(function(char)
        task.wait(0.1)
        if p ~= LocalPlayer then HookKillOnChar(char) end
    end)
end)

RunService.RenderStepped:Connect(function()
    if not Config.KillCounter.Enabled then KillLabel.Visible = false return end
    KillLabel.Text     = "💀 Kills: " .. Config.KillCounter.Count
    KillLabel.Position = Vector2.new(Camera.ViewportSize.X / 2 - 50, 40)
    KillLabel.Visible  = true
end)

local FPSLabel = Drawing.new("Text")
FPSLabel.Visible      = false
FPSLabel.Size         = 16
FPSLabel.Font         = Drawing.Fonts.UI
FPSLabel.Color        = Color3.fromRGB(50, 255, 100)
FPSLabel.Outline      = true
FPSLabel.OutlineColor = Color3.new(0, 0, 0)

RunService.RenderStepped:Connect(function(dt)
    if not Config.FPSDisplay.Enabled then FPSLabel.Visible = false return end
    local fc = Config.FPSDisplay
    fc._frames = fc._frames + 1
    fc._timer  = fc._timer  + dt
    if fc._timer >= 0.5 then
        fc._val    = math.floor(fc._frames / fc._timer)
        fc._frames = 0
        fc._timer  = 0
    end
    local fpsColor = fc._val >= 55 and Color3.fromRGB(50,255,100)
                  or fc._val >= 30 and Color3.fromRGB(255,200,50)
                  or                    Color3.fromRGB(255,50,50)
    FPSLabel.Color    = fpsColor
    FPSLabel.Text     = "FPS: " .. fc._val
    FPSLabel.Position = Vector2.new(8, 8)
    FPSLabel.Visible  = true
end)

local PingLabel = Drawing.new("Text")
PingLabel.Visible      = false
PingLabel.Size         = 16
PingLabel.Font         = Drawing.Fonts.UI
PingLabel.Color        = Color3.fromRGB(100, 200, 255)
PingLabel.Outline      = true
PingLabel.OutlineColor = Color3.new(0, 0, 0)

local _lastPing = 0
task.spawn(function()
    while true do
        task.wait(2)
        pcall(function()
            _lastPing = math.floor(game:GetService("Stats").Network.ServerStatsItem["Data Ping"]:GetValue())
        end)
    end
end)

RunService.RenderStepped:Connect(function()
    if not Config.PingDisplay.Enabled then PingLabel.Visible = false return end
    local pingColor = _lastPing < 80  and Color3.fromRGB(50,255,100)
                   or _lastPing < 150 and Color3.fromRGB(255,200,50)
                   or                     Color3.fromRGB(255,50,50)
    PingLabel.Color    = pingColor
    PingLabel.Text     = "PING: " .. _lastPing .. "ms"
    PingLabel.Position = Vector2.new(8, 28)
    PingLabel.Visible  = true
end)

local AntiAFKRunning = false
local function ToggleAntiAFK(state)
    Config.AntiAFK.Enabled = state
    if state and not AntiAFKRunning then
        AntiAFKRunning = true
        task.spawn(function()
            while Config.AntiAFK.Enabled do
                task.wait(55)
                if Config.AntiAFK.Enabled then
                    local char = LocalPlayer.Character
                    local hum  = char and char:FindFirstChildOfClass("Humanoid")
                    if hum then pcall(function() hum.Jump = true end) end
                end
            end
            AntiAFKRunning = false
        end)
    end
end

RunService.RenderStepped:Connect(function(dt)
    if not Config.RainbowESP.Enabled then return end
    Config.RainbowESP._hue = (Config.RainbowESP._hue + dt * 80) % 360
    Config.ESP.Color = Color3.fromHSV(Config.RainbowESP._hue / 360, 1, 1)
end)

local _origGravity = nil
local function ApplyGravity()
    local ws = game:GetService("Workspace")
    if Config.Gravity.Enabled then
        _origGravity = _origGravity or ws.Gravity
        ws.Gravity   = Config.Gravity.Value
    else
        if _origGravity then ws.Gravity = _origGravity end
    end
end

local AutoRespawnConn = nil
local function ToggleAutoRespawn(state)
    Config.AutoRespawn.Enabled = state
    if AutoRespawnConn then AutoRespawnConn:Disconnect() AutoRespawnConn = nil end
    if state then
        AutoRespawnConn = LocalPlayer.CharacterRemoving:Connect(function()
            if Config.AutoRespawn.Enabled then
                task.wait(1.5)
                pcall(function() LocalPlayer:LoadCharacter() end)
            end
        end)
    end
end

local function TeleportToNearest()
    local char = LocalPlayer.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    if not root then return "Sem personagem" end
    local closest, closestDist = nil, math.huge
    for _, p in ipairs(Players:GetPlayers()) do
        if p == LocalPlayer then continue end
        local pr = p.Character and p.Character:FindFirstChild("HumanoidRootPart")
        if pr then
            local d = (pr.Position - root.Position).Magnitude
            if d < closestDist then closestDist = d closest = pr end
        end
    end
    if closest then
        root.CFrame = closest.CFrame * CFrame.new(0, 3, 3)
        return "✅ Teleportado!"
    end
    return "Nenhum inimigo encontrado"
end

local WH2D = {}

RunService.RenderStepped:Connect(function()
    if not Config.Wallhack2D.Enabled then
        for _, d in pairs(WH2D) do
            for _, l in ipairs(d) do pcall(function() l.Visible = false end) end
        end
        return
    end
    for _, player in ipairs(Players:GetPlayers()) do
        if player == LocalPlayer then continue end
        if not IsAlive(player) then
            if WH2D[player] then
                for _, l in ipairs(WH2D[player]) do
                    pcall(function() l.Visible = false end)
                end
            end
            continue
        end
        local char = player.Character
        local root = char and char:FindFirstChild("HumanoidRootPart")
        local head = char and char:FindFirstChild("Head")
        if not root or not head then continue end

        local topSP, _ = Camera:WorldToViewportPoint(head.Position + Vector3.new(0, 1.2, 0))
        local botSP, _ = Camera:WorldToViewportPoint(root.Position - Vector3.new(0, 3, 0))
        if topSP.Z < 0 then continue end

        local top = Vector2.new(topSP.X, topSP.Y)
        local bot = Vector2.new(botSP.X, botSP.Y)
        local h   = math.abs(bot.Y - top.Y)
        local w   = h * 0.45
        local col = Config.ESP.Color

        if not WH2D[player] then
            WH2D[player] = {}
            for i = 1, 4 do
                local l = Drawing.new("Line")
                l.Visible   = false
                l.Thickness = 1.5
                l.Color     = col
                table.insert(WH2D[player], l)
            end
        end
        local lines = WH2D[player]
        local tl = Vector2.new(top.X - w, top.Y)
        local tr = Vector2.new(top.X + w, top.Y)
        local bl = Vector2.new(top.X - w, bot.Y)
        local br = Vector2.new(top.X + w, bot.Y)
        local pts = {{tl,tr},{tr,br},{br,bl},{bl,tl}}
        for i, seg in ipairs(pts) do
            lines[i].From    = seg[1]
            lines[i].To      = seg[2]
            lines[i].Color   = col
            lines[i].Visible = true
        end
    end
    for player, lines in pairs(WH2D) do
        if not player or not player.Parent then
            for _, l in ipairs(lines) do pcall(function() l:Remove() end) end
            WH2D[player] = nil
        end
    end
end)

local _origSizes = {}
local function ApplyPlayerSize()
    local char = LocalPlayer.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum then return end
    local bd = hum:FindFirstChild("BodyDepthScale")
        or hum:FindFirstChild("BodyHeightScale")
    if Config.PlayerSize.Enabled then
        local pct = Config.PlayerSize.Value / 100
        for _, scaleName in ipairs({
            "BodyDepthScale","BodyHeightScale","BodyWidthScale",
            "HeadScale","RightArmScale","LeftArmScale",
            "RightLegScale","LeftLegScale"
        }) do
            local v = hum:FindFirstChild(scaleName)
            if v then
                if not _origSizes[scaleName] then
                    _origSizes[scaleName] = v.Value
                end
                v.Value = _origSizes[scaleName] * pct
            end
        end
    else
        for scaleName, orig in pairs(_origSizes) do
            local v = hum:FindFirstChild(scaleName)
            if v then v.Value = orig end
        end
        _origSizes = {}
    end
end

local SpeedBoostActive = false
local SpeedBoostConn   = nil
local function SetSpeedBoost(state)
    SpeedBoostActive = state
    if SpeedBoostConn then SpeedBoostConn:Disconnect() SpeedBoostConn = nil end
    if state then
        SpeedBoostConn = RunService.Heartbeat:Connect(function()
            local char = LocalPlayer.Character
            local hum  = char and char:FindFirstChildOfClass("Humanoid")
            if hum then
                local base = Config.Speed.Enabled and Config.Speed.Value or 16
                hum.WalkSpeed = base + Config.SpeedBoost.Value * 5
            end
        end)
    else
        local char = LocalPlayer.Character
        local hum  = char and char:FindFirstChildOfClass("Humanoid")
        if hum then
            hum.WalkSpeed = Config.Speed.Enabled and Config.Speed.Value or 16
        end
    end
end

local FlyConnection = nil
local FlyBV = nil
local FlyBG = nil

local FlyGui = nil
local flyJoyDir = Vector2.new(0, 0)
local flyUp = false
local flyDown = false

local function CreateFlyJoystick()
    if FlyGui then FlyGui:Destroy() end
    FlyGui = Instance.new("ScreenGui")
    FlyGui.Name = "KX_FlyJoy"
    FlyGui.ResetOnSpawn = false
    FlyGui.DisplayOrder = 50
    pcall(function() FlyGui.Parent = game:GetService("CoreGui") end)
    if not FlyGui.Parent then FlyGui.Parent = LocalPlayer:WaitForChild("PlayerGui") end

    local joyBase = Instance.new("Frame", FlyGui)
    joyBase.Size = UDim2.new(0, 110, 0, 110)
    joyBase.Position = UDim2.new(0, 20, 1, -140)
    joyBase.BackgroundColor3 = Color3.fromRGB(255,255,255)
    joyBase.BackgroundTransparency = 0.75
    joyBase.BorderSizePixel = 0
    local jbc = Instance.new("UICorner", joyBase) jbc.CornerRadius = UDim.new(1,0)

    local joyKnob = Instance.new("Frame", joyBase)
    joyKnob.Size = UDim2.new(0, 44, 0, 44)
    joyKnob.Position = UDim2.new(0.5, -22, 0.5, -22)
    joyKnob.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
    joyKnob.BackgroundTransparency = 0.2
    joyKnob.BorderSizePixel = 0
    local jkc = Instance.new("UICorner", joyKnob) jkc.CornerRadius = UDim.new(1,0)

    local upBtn = Instance.new("TextButton", FlyGui)
    upBtn.Size = UDim2.new(0, 52, 0, 52)
    upBtn.Position = UDim2.new(1, -75, 1, -140)
    upBtn.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
    upBtn.BackgroundTransparency = 0.25
    upBtn.Text = "▲"
    upBtn.TextColor3 = Color3.fromRGB(255,255,255)
    upBtn.TextSize = 22
    upBtn.Font = Enum.Font.GothamBold
    upBtn.BorderSizePixel = 0
    local ubc = Instance.new("UICorner", upBtn) ubc.CornerRadius = UDim.new(0,12)

    local downBtn = Instance.new("TextButton", FlyGui)
    downBtn.Size = UDim2.new(0, 52, 0, 52)
    downBtn.Position = UDim2.new(1, -75, 1, -80)
    downBtn.BackgroundColor3 = Color3.fromRGB(80, 80, 100)
    downBtn.BackgroundTransparency = 0.25
    downBtn.Text = "▼"
    downBtn.TextColor3 = Color3.fromRGB(255,255,255)
    downBtn.TextSize = 22
    downBtn.Font = Enum.Font.GothamBold
    downBtn.BorderSizePixel = 0
    local dbc = Instance.new("UICorner", downBtn) dbc.CornerRadius = UDim.new(0,12)

    local joyDragging = false
    local joyCenter = nil
    local baseRadius = 55

    joyBase.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch
        or input.UserInputType == Enum.UserInputType.MouseButton1 then
            joyDragging = true
            local abs = joyBase.AbsolutePosition
            local sz  = joyBase.AbsoluteSize
            joyCenter = abs + sz/2
        end
    end)

    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch
        or input.UserInputType == Enum.UserInputType.MouseButton1 then
            joyDragging = false
            flyJoyDir = Vector2.new(0, 0)
            joyKnob.Position = UDim2.new(0.5, -22, 0.5, -22)
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if joyDragging and joyCenter and (
            input.UserInputType == Enum.UserInputType.Touch or
            input.UserInputType == Enum.UserInputType.MouseMovement
        ) then
            local delta = Vector2.new(input.Position.X - joyCenter.X, input.Position.Y - joyCenter.Y)
            local dist = math.min(delta.Magnitude, baseRadius)
            local dir2 = delta.Magnitude > 0 and delta.Unit or Vector2.new(0,0)
            flyJoyDir = dir2 * (dist / baseRadius)
            joyKnob.Position = UDim2.new(0.5, dir2.X * dist - 22, 0.5, dir2.Y * dist - 22)
        end
    end)

    upBtn.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.Touch or i.UserInputType == Enum.UserInputType.MouseButton1 then
            flyUp = true
        end
    end)
    upBtn.InputEnded:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.Touch or i.UserInputType == Enum.UserInputType.MouseButton1 then
            flyUp = false
        end
    end)
    downBtn.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.Touch or i.UserInputType == Enum.UserInputType.MouseButton1 then
            flyDown = true
        end
    end)
    downBtn.InputEnded:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.Touch or i.UserInputType == Enum.UserInputType.MouseButton1 then
            flyDown = false
        end
    end)
end

local function CleanFly(char)
    if FlyBV then pcall(function() FlyBV:Destroy() end) FlyBV = nil end
    if FlyBG then pcall(function() FlyBG:Destroy() end) FlyBG = nil end
    if FlyConnection then FlyConnection:Disconnect() FlyConnection = nil end
    if FlyGui then FlyGui:Destroy() FlyGui = nil end
    flyJoyDir = Vector2.new(0, 0)
    flyUp = false
    flyDown = false
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if hum then
        hum.PlatformStand = false
        if not Config.Spin.Enabled then
            hum.AutoRotate = true
        end
    end
end

local function ToggleFly(state)
    Config.Fly.Enabled = state
    local char = LocalPlayer.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    local hum  = char:FindFirstChildOfClass("Humanoid")
    if not root or not hum then return end

    if state then
        hum.PlatformStand = true
        hum.AutoRotate = false

        FlyBV = Instance.new("BodyVelocity")
        FlyBV.Velocity = Vector3.new(0, 0, 0)
        FlyBV.MaxForce = Vector3.new(1e6, 1e6, 1e6)
        FlyBV.Parent = root

        FlyBG = Instance.new("BodyGyro")
        FlyBG.MaxTorque = Vector3.new(1e6, 1e6, 1e6)
        FlyBG.P = 5000
        FlyBG.D = 100
        FlyBG.Parent = root

        CreateFlyJoystick()

        FlyConnection = RunService.Heartbeat:Connect(function()
            if not Config.Fly.Enabled then return end
            local cf    = Camera.CFrame
            local speed = Config.Fly.Speed
            local dir   = Vector3.new()

            if flyJoyDir.Magnitude > 0.05 then
                dir = dir + cf.LookVector * (-flyJoyDir.Y)
                dir = dir + cf.RightVector * flyJoyDir.X
            end
            if flyUp   then dir = dir + Vector3.new(0, 1, 0) end
            if flyDown  then dir = dir - Vector3.new(0, 1, 0) end

            if UserInputService:IsKeyDown(Enum.KeyCode.W) then dir = dir + cf.LookVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.S) then dir = dir - cf.LookVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.A) then dir = dir - cf.RightVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.D) then dir = dir + cf.RightVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.Space) then dir = dir + Vector3.new(0,1,0) end
            if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then dir = dir - Vector3.new(0,1,0) end

            if dir.Magnitude > 0 then dir = dir.Unit end

            FlyBV.Velocity = dir * speed
            FlyBG.CFrame = cf
        end)
    else
        CleanFly(char)
    end
end

local function ToggleSpeed(state)
    Config.Speed.Enabled = state
    local char = LocalPlayer.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if hum then
        hum.WalkSpeed = state and Config.Speed.Value or 16
    end
end

local HealthConn = nil
local function ToggleInfiniteHealth(state)
    Config.InfiniteHealth.Enabled = state
    if state then
        HealthConn = RunService.Heartbeat:Connect(function()
            local char = LocalPlayer.Character
            if char then
                local hum = char:FindFirstChildOfClass("Humanoid")
                if hum and hum.Health < hum.MaxHealth then
                    hum.Health = hum.MaxHealth
                end
            end
        end)
    else
        if HealthConn then HealthConn:Disconnect() end
    end
end

local function ApplyHeadshotToTool(tool)
    if not Config.InfiniteHeadshot.Enabled then return end
    for _, v in ipairs(tool:GetDescendants()) do
        if v:IsA("LocalScript") or v:IsA("Script") then
            pcall(function()
                local env = getfenv(v)
                env.headshot         = true
                env.isHeadshot       = true
                env.headshotMult     = 999
                env.damageMultiplier = 999
                env.criticalHit      = true
                env.headShotBool     = true
            end)
        end
        if v:IsA("NumberValue") or v:IsA("IntValue") then
            local name = v.Name:lower()
            if name:find("headshot") or name:find("damagemult") or name:find("critical") then
                pcall(function() v.Value = 999 end)
            end
        end
    end
end

local function ToggleInfiniteHeadshot(state)
    Config.InfiniteHeadshot.Enabled = state
    if state then
        local char = LocalPlayer.Character
        if char then
            for _, tool in ipairs(char:GetChildren()) do
                if tool:IsA("Tool") then ApplyHeadshotToTool(tool) end
            end
        end
    end
end

LocalPlayer.CharacterAdded:Connect(function(char)
    char.ChildAdded:Connect(function(child)
        if child:IsA("Tool") and Config.InfiniteHeadshot.Enabled then
            task.wait(0.1) 
            ApplyHeadshotToTool(child)
        end
    end)
end)
if LocalPlayer.Character then
    LocalPlayer.Character.ChildAdded:Connect(function(child)
        if child:IsA("Tool") and Config.InfiniteHeadshot.Enabled then
            task.wait(0.1)
            ApplyHeadshotToTool(child)
        end
    end)
end

local OriginalFireRates = {}
local FastShootLoop = nil
local isTriggerHeld = false

UserInputService.InputBegan:Connect(function(input, gpe)
    if gpe then return end
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        isTriggerHeld = true
    end
end)
UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        isTriggerHeld = false
    end
end)

local function ApplyFastShoot()
    if FastShootLoop then
        FastShootLoop:Disconnect()
        FastShootLoop = nil
    end

    if not Config.FastShoot.Enabled then
        for v, orig in pairs(OriginalFireRates) do
            pcall(function()
                if typeof(orig) == "number" then
                    v.Value = orig
                end
            end)
        end
        OriginalFireRates = {}
        return
    end

    local function PatchToolValues(tool)
        for _, v in ipairs(tool:GetDescendants()) do
            if v:IsA("NumberValue") or v:IsA("IntValue") then
                local n = v.Name:lower()
                if n == "firerate" or n == "fire_rate" or n == "shootcooldown"
                or n == "cooldown" or n == "delay" or n == "waittime"
                or n == "rpm" or n == "firecooldown" then
                    if not OriginalFireRates[v] then
                        OriginalFireRates[v] = v.Value
                    end
                    local orig = OriginalFireRates[v]
                    if n == "rpm" then
                        pcall(function() v.Value = orig * Config.FastShoot.Multiplier end)
                    else
                        pcall(function() v.Value = math.max(0.01, orig / Config.FastShoot.Multiplier) end)
                    end
                end
            end
            if v:IsA("LocalScript") or v:IsA("Script") then
                pcall(function()
                    local env = getfenv(v)
                    local names = {"FireRate","fireRate","fire_rate","Cooldown","cooldown",
                                   "ShootCooldown","shootCooldown","Delay","delay","WaitTime","waitTime"}
                    for _, key in ipairs(names) do
                        if env[key] ~= nil and type(env[key]) == "number" then
                            if not OriginalFireRates[key..tostring(v)] then
                                OriginalFireRates[key..tostring(v)] = env[key]
                            end
                            env[key] = math.max(0.01, OriginalFireRates[key..tostring(v)] / Config.FastShoot.Multiplier)
                        end
                    end
                    env.canShoot = true
                    env.CanShoot = true
                end)
            end
        end
    end

    local running = true
    FastShootLoop = {
        Disconnect = function() running = false end
    }

    task.spawn(function()
        while running and Config.FastShoot.Enabled do
            local char = LocalPlayer.Character
            if char then
                for _, tool in ipairs(char:GetChildren()) do
                    if tool:IsA("Tool") then

                        PatchToolValues(tool)

                        for _, v in ipairs(tool:GetDescendants()) do
                            if v:IsA("LocalScript") or v:IsA("Script") then
                                pcall(function()
                                    local env = getfenv(v)

                                    if env.canShoot == false then env.canShoot = true end
                                    if env.CanShoot == false then env.CanShoot = true end
                                    if env.canFire  == false then env.canFire  = true end
                                    if env.CanFire  == false then env.CanFire  = true end
                                    if env.isShooting == true then env.isShooting = false end
                                    if env.shooting   == true then env.shooting   = false end
                                    if env.isReloading == true then env.isReloading = false end

                                    local mult = Config.FastShoot.Multiplier
                                    if type(env.FireRate) == "number" and env.FireRate > 0.01 then
                                        env.FireRate = math.max(0.01, env.FireRate / mult)
                                    end
                                    if type(env.fireRate) == "number" and env.fireRate > 0.01 then
                                        env.fireRate = math.max(0.01, env.fireRate / mult)
                                    end
                                    if type(env.Cooldown) == "number" and env.Cooldown > 0.01 then
                                        env.Cooldown = math.max(0.01, env.Cooldown / mult)
                                    end
                                    if type(env.cooldown) == "number" and env.cooldown > 0.01 then
                                        env.cooldown = math.max(0.01, env.cooldown / mult)
                                    end
                                end)
                            end
                        end

                    end
                end
            end
            task.wait(0)
        end
    end)
end

local _Lighting     = game:GetService("Lighting")
local _OptConns     = {}
local _OptOriginals = {}

local function OPT_ToggleAll(state)
    for _, c in ipairs(_OptConns) do pcall(function() c:Disconnect() end) end
    _OptConns = {}

    if state then
        _OptOriginals.GlobalShadows  = _Lighting.GlobalShadows
        _OptOriginals.Technology     = _Lighting.Technology
        _OptOriginals.Ambient        = _Lighting.Ambient
        _OptOriginals.OutdoorAmbient = _Lighting.OutdoorAmbient
        _OptOriginals.Brightness     = _Lighting.Brightness
        _OptOriginals.FogEnd         = _Lighting.FogEnd
        _OptOriginals.FogStart       = _Lighting.FogStart

        _Lighting.GlobalShadows  = false
        _Lighting.Technology     = Enum.Technology.Compatibility
        _Lighting.Ambient        = Color3.fromRGB(150, 150, 150)
        _Lighting.OutdoorAmbient = Color3.fromRGB(150, 150, 150)
        _Lighting.Brightness     = 2
        _Lighting.FogEnd         = 100000
        _Lighting.FogStart       = 99999

        for _, v in ipairs(_Lighting:GetDescendants()) do
            if v:IsA("BlurEffect") or v:IsA("ColorCorrectionEffect")
            or v:IsA("SunRaysEffect") or v:IsA("DepthOfFieldEffect")
            or v:IsA("BloomEffect")  or v:IsA("MotionBlurEffect") then
                pcall(function() v.Enabled = false end)
            end
        end

        for _, v in ipairs(_Lighting:GetChildren()) do
            if v:IsA("Sky") then
                _OptOriginals._sky = v
                _OptOriginals._skyParent = v.Parent
                pcall(function() v.Parent = nil end)
            end
            if v:IsA("Atmosphere") then
                _OptOriginals._atmDensity = v.Density
                _OptOriginals._atmHaze    = v.Haze
                pcall(function() v.Density = 0; v.Haze = 0 end)
            end
        end

        for _, v in ipairs(workspace:GetDescendants()) do
            if v:IsA("ParticleEmitter") or v:IsA("Trail") or v:IsA("Smoke")
            or v:IsA("Fire") or v:IsA("Sparkles") or v:IsA("Beam") then
                pcall(function() v.Enabled = false end)
            end
        end
        _OptConns[#_OptConns+1] = workspace.DescendantAdded:Connect(function(v)
            if v:IsA("ParticleEmitter") or v:IsA("Trail") or v:IsA("Smoke")
            or v:IsA("Fire") or v:IsA("Sparkles") or v:IsA("Beam") then
                pcall(function() v.Enabled = false end)
            end
        end)

        pcall(function()
            _OptOriginals.StreamingMin = workspace.StreamingMinRadius
            workspace.StreamingEnabled   = true
            workspace.StreamingMinRadius = 32
        end)

        pcall(function()
            local RS = game:GetService("RenderSettings")
            RS.QualityLevel        = Enum.QualityLevel.Level01
            RS.AntialiasingMode    = Enum.AntialiasingMode.Disabled
            RS.MeshPartDetailLevel = Enum.MeshPartDetailLevel.Disabled
            RS.EagerBulkExecution  = true
        end)

        print("✅ [OPT] Otimizações aplicadas!")

    else
        pcall(function() _Lighting.GlobalShadows  = _OptOriginals.GlobalShadows end)
        pcall(function() _Lighting.Technology     = _OptOriginals.Technology end)
        pcall(function() _Lighting.Ambient        = _OptOriginals.Ambient end)
        pcall(function() _Lighting.OutdoorAmbient = _OptOriginals.OutdoorAmbient end)
        pcall(function() _Lighting.Brightness     = _OptOriginals.Brightness end)
        pcall(function() _Lighting.FogEnd         = _OptOriginals.FogEnd end)
        pcall(function() _Lighting.FogStart       = _OptOriginals.FogStart end)

        for _, v in ipairs(_Lighting:GetDescendants()) do
            if v:IsA("BlurEffect") or v:IsA("ColorCorrectionEffect")
            or v:IsA("SunRaysEffect") or v:IsA("DepthOfFieldEffect")
            or v:IsA("BloomEffect")  or v:IsA("MotionBlurEffect") then
                pcall(function() v.Enabled = true end)
            end
        end

        pcall(function()
            if _OptOriginals._sky then
                _OptOriginals._sky.Parent = _OptOriginals._skyParent or _Lighting
            end
        end)
        pcall(function()
            for _, v in ipairs(_Lighting:GetChildren()) do
                if v:IsA("Atmosphere") then
                    v.Density = _OptOriginals._atmDensity or 0.35
                    v.Haze    = _OptOriginals._atmHaze    or 0
                end
            end
        end)

        for _, v in ipairs(workspace:GetDescendants()) do
            if v:IsA("ParticleEmitter") or v:IsA("Trail") or v:IsA("Smoke")
            or v:IsA("Fire") or v:IsA("Sparkles") or v:IsA("Beam") then
                pcall(function() v.Enabled = true end)
            end
        end

        pcall(function()
            workspace.StreamingMinRadius = _OptOriginals.StreamingMin or 512
        end)

        pcall(function()
            local RS = game:GetService("RenderSettings")
            RS.QualityLevel        = Enum.QualityLevel.Automatic
            RS.AntialiasingMode    = Enum.AntialiasingMode.Automatic
            RS.MeshPartDetailLevel = Enum.MeshPartDetailLevel.Automatic
        end)

        print("🔄 [OPT] Otimizações desativadas.")
    end
end

local function PatchTools()
    local function ApplyToTool(tool)
        for _, v in ipairs(tool:GetDescendants()) do
            if v:IsA("Script") or v:IsA("LocalScript") then
                pcall(function()
                    local env = getfenv(v)
                    if Config.InfiniteAmmo.Enabled or Config.NoReload.Enabled then
                        env.ammo = 9999
                        env.maxAmmo = 9999
                        env.reloadTime = Config.NoReload.Enabled and 0 or (env.reloadTime or 2)
                        env.ReloadTime = env.reloadTime
                    end
                    if Config.FastReload.Enabled and not Config.NoReload.Enabled then
                        local orig = env.reloadTime or env.ReloadTime or 2
                        env.reloadTime = math.max(0.05, orig / Config.FastReload.Speed)
                        env.ReloadTime = env.reloadTime
                    end
                end)
            end
            if v:IsA("IntValue") and v.Name:lower():find("ammo") then
                if Config.InfiniteAmmo.Enabled then v.Value = 9999 end
            end
            if v:IsA("NumberValue") and v.Name:lower():find("reload") then
                if Config.NoReload.Enabled then
                    pcall(function() v.Value = 0 end)
                elseif Config.FastReload.Enabled then
                    if not Config.FastReload.OriginalTimes[v] then
                        Config.FastReload.OriginalTimes[v] = v.Value
                    end
                    pcall(function()
                        v.Value = math.max(0.05, Config.FastReload.OriginalTimes[v] / Config.FastReload.Speed)
                    end)
                else
                    if Config.FastReload.OriginalTimes[v] then
                        pcall(function() v.Value = Config.FastReload.OriginalTimes[v] end)
                    end
                end
            end
        end
    end

    local char = LocalPlayer.Character
    if char then
        for _, tool in ipairs(char:GetChildren()) do
            if tool:IsA("Tool") then ApplyToTool(tool) end
        end
    end

    LocalPlayer.CharacterAdded:Connect(function(newChar)
        newChar.ChildAdded:Connect(function(child)
            if child:IsA("Tool") then ApplyToTool(child) end
        end)
    end)
end

local function HookAmmoValue(v)
    v.Changed:Connect(function()
        if Config.InfiniteAmmo.Enabled and v.Value < 9999 then
            v.Value = 9999
        end
    end)
    if Config.InfiniteAmmo.Enabled then v.Value = 9999 end
end

local function HookAmmoOnTool(tool)
    for _, v in ipairs(tool:GetDescendants()) do
        if v:IsA("IntValue") and v.Name:lower():find("ammo") then
            HookAmmoValue(v)
        end
    end
    tool.DescendantAdded:Connect(function(v)
        if v:IsA("IntValue") and v.Name:lower():find("ammo") then
            HookAmmoValue(v)
        end
    end)
end

LocalPlayer.CharacterAdded:Connect(function(char)
    char.ChildAdded:Connect(function(child)
        if child:IsA("Tool") then HookAmmoOnTool(child) end
    end)
end)
if LocalPlayer.Character then
    for _, tool in ipairs(LocalPlayer.Character:GetChildren()) do
        if tool:IsA("Tool") then HookAmmoOnTool(tool) end
    end
    LocalPlayer.Character.ChildAdded:Connect(function(child)
        if child:IsA("Tool") then HookAmmoOnTool(child) end
    end)
end

PatchTools()

local SpinConn = nil
local function ToggleSpin(state)
    Config.Spin.Enabled = state
    if SpinConn then SpinConn:Disconnect() SpinConn = nil end

    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    
    if state then
        if hum then hum.AutoRotate = false end
        
        SpinConn = RunService.Heartbeat:Connect(function()
            local c = LocalPlayer.Character
            local root = c and c:FindFirstChild("HumanoidRootPart")
            local h = c and c:FindFirstChildOfClass("Humanoid")
            if not root or not h then return end
            
            h.AutoRotate = false
            root.AssemblyAngularVelocity = Vector3.new(0, Config.Spin.Speed * 10, 0)
        end)
    else
        if hum and not Config.Fly.Enabled then
            hum.AutoRotate = true
        end
    end
end

local function ToggleInvisible(state)
    Config.Invisible.Enabled = state
    local char = LocalPlayer.Character
    if not char then return end
    for _, v in ipairs(char:GetDescendants()) do
        if v:IsA("BasePart") and v.Name ~= "HumanoidRootPart" then
            pcall(function() v.LocalTransparencyModifier = state and 1 or 0 end)
        end
    end
end

local function ToggleBigHead(state)
    Config.BigHead.Enabled = state
    local char = LocalPlayer.Character
    if not char then return end
    local head = char:FindFirstChild("Head")
    if head then
        pcall(function()
            head.Size = state
                and Vector3.new(Config.BigHead.Scale * 2, Config.BigHead.Scale, Config.BigHead.Scale)
                or  Vector3.new(2, 1, 1)
        end)
    end
end

local RainbowCharConn = nil
local function ToggleRainbowChar(state)
    Config.RainbowChar.Enabled = state
    if RainbowCharConn then RainbowCharConn:Disconnect() RainbowCharConn = nil end
    if state then
        RainbowCharConn = RunService.Heartbeat:Connect(function(dt)
            Config.RainbowChar._hue = (Config.RainbowChar._hue + dt * 0.5) % 1
            local color = Color3.fromHSV(Config.RainbowChar._hue, 1, 1)
            local char = LocalPlayer.Character
            if not char then return end
            for _, v in ipairs(char:GetDescendants()) do
                if v:IsA("BasePart") then
                    pcall(function() v.Color = color end)
                end
            end
        end)
    else
        local char = LocalPlayer.Character
        if char then
            for _, v in ipairs(char:GetDescendants()) do
                if v:IsA("BasePart") then
                    pcall(function() v.Color = Color3.fromRGB(163, 162, 165) end)
                end
            end
        end
    end
end

local _trailObjs = nil
local function ToggleTrailFX(state)
    Config.TrailFX.Enabled = state
    if not state then
        if _trailObjs then
            pcall(function() _trailObjs.trail:Destroy() end)
            pcall(function() _trailObjs.a0:Destroy() end)
            pcall(function() _trailObjs.a1:Destroy() end)
            _trailObjs = nil
        end
        return
    end
    local char = LocalPlayer.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    local a0 = Instance.new("Attachment", root)
    a0.Position = Vector3.new(0, 1, 0)
    local a1 = Instance.new("Attachment", root)
    a1.Position = Vector3.new(0, -1, 0)
    local trail = Instance.new("Trail")
    trail.Attachment0 = a0
    trail.Attachment1 = a1
    trail.Lifetime = 0.6
    trail.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 50, 50)),
        ColorSequenceKeypoint.new(0.5, Color3.fromRGB(80, 50, 255)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(50, 220, 255)),
    })
    trail.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 0),
        NumberSequenceKeypoint.new(1, 1),
    })
    trail.Parent = root
    _trailObjs = { trail = trail, a0 = a0, a1 = a1 }
end

local FreezeConn = nil
local function ToggleFreezeEnemies(state)
    Config.FreezeEnemies.Enabled = state
    if FreezeConn then FreezeConn:Disconnect() FreezeConn = nil end
    if state then
        FreezeConn = RunService.Heartbeat:Connect(function()
            for _, player in ipairs(Players:GetPlayers()) do
                if player == LocalPlayer then continue end
                local char = player.Character
                local hum = char and char:FindFirstChildOfClass("Humanoid")
                if hum then
                    pcall(function() hum.WalkSpeed = 0 hum.JumpPower = 0 end)
                end
            end
        end)
    else
        for _, player in ipairs(Players:GetPlayers()) do
            if player == LocalPlayer then continue end
            local char = player.Character
            local hum = char and char:FindFirstChildOfClass("Humanoid")
            if hum then
                pcall(function() hum.WalkSpeed = 16 hum.JumpPower = 50 end)
            end
        end
    end
end

local _cloneModel = nil
local GhostCloneConn = nil
local function ToggleGhostClone(state)
    Config.GhostClone.Enabled = state
    if GhostCloneConn then GhostCloneConn:Disconnect() GhostCloneConn = nil end
    if _cloneModel then _cloneModel:Destroy() _cloneModel = nil end
    if not state then return end
    local char = LocalPlayer.Character
    if not char then return end
    _cloneModel = char:Clone()
    _cloneModel.Name = "KX_GhostClone"
    for _, v in ipairs(_cloneModel:GetDescendants()) do
        if v:IsA("BasePart") then
            v.Transparency = 0.65
            v.CanCollide   = false
            v.Anchored     = true
            pcall(function() v.Color = Color3.fromRGB(80, 180, 255) end)
        end
        if v:IsA("Humanoid") or v:IsA("LocalScript") or v:IsA("Script") then
            pcall(function() v:Destroy() end)
        end
    end
    _cloneModel.Parent = Workspace
    GhostCloneConn = RunService.Heartbeat:Connect(function()
        if not Config.GhostClone.Enabled or not _cloneModel then return end
        local root = char:FindFirstChild("HumanoidRootPart")
        local cloneRoot = _cloneModel:FindFirstChild("HumanoidRootPart")
        if root and cloneRoot then
            pcall(function()
                cloneRoot.CFrame = root.CFrame * CFrame.new(3.5, 0, 0)
            end)
        end
    end)
end

local _nvCC = nil
local function ToggleNightVision(state)
    Config.NightVision.Enabled = state
    local L = game:GetService("Lighting")
    if state then
        if not _nvCC then
            _nvCC = Instance.new("ColorCorrectionEffect")
            _nvCC.Name   = "KX_NightVision"
            _nvCC.Parent = L
        end
        _nvCC.TintColor  = Color3.fromRGB(170, 255, 170)
        _nvCC.Brightness = 0.18
        _nvCC.Contrast   = 0.4
        _nvCC.Saturation = -0.5
        _nvCC.Enabled    = true
        pcall(function()
            L.Ambient        = Color3.fromRGB(60, 110, 60)
            L.OutdoorAmbient = Color3.fromRGB(60, 110, 60)
        end)
    else
        if _nvCC then _nvCC:Destroy() _nvCC = nil end
        if not Config.FullBright.Enabled then
            pcall(function()
                L.Ambient        = Color3.fromRGB(70, 70, 70)
                L.OutdoorAmbient = Color3.fromRGB(127, 127, 127)
            end)
        end
    end
end

local DiscoConn = nil
local function ToggleDiscoMode(state)
    Config.DiscoMode.Enabled = state
    if DiscoConn then DiscoConn:Disconnect() DiscoConn = nil end
    local L = game:GetService("Lighting")
    if state then
        DiscoConn = RunService.Heartbeat:Connect(function(dt)
            Config.DiscoMode._hue = (Config.DiscoMode._hue + dt * 1.8) % 1
            local c = Color3.fromHSV(Config.DiscoMode._hue, 1, 1)
            pcall(function()
                L.Ambient        = c
                L.OutdoorAmbient = c
            end)
        end)
    else
        pcall(function()
            L.Ambient        = Color3.fromRGB(70, 70, 70)
            L.OutdoorAmbient = Color3.fromRGB(127, 127, 127)
        end)
    end
end

local _nameTagBB = nil
local function ToggleNameTag(state)
    Config.NameTag.Enabled = state
    if not state then
        if _nameTagBB then _nameTagBB:Destroy() _nameTagBB = nil end
        return
    end
    local char = LocalPlayer.Character
    local head = char and char:FindFirstChild("Head")
    if not head then return end
    if _nameTagBB then _nameTagBB:Destroy() end
    local bb = Instance.new("BillboardGui")
    bb.Name        = "KX_NameTag"
    bb.AlwaysOnTop = true
    bb.Size        = UDim2.new(0, 220, 0, 40)
    bb.StudsOffset = Vector3.new(0, 3.2, 0)
    bb.Adornee     = head
    bb.Parent      = head
    local lbl = Instance.new("TextLabel", bb)
    lbl.Size = UDim2.new(1, 0, 1, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text             = "⚡ " .. Config.NameTag.Text .. " ⚡"
    lbl.TextColor3       = Color3.fromRGB(255, 50, 50)
    lbl.TextSize         = 14
    lbl.Font             = Enum.Font.GothamBold
    lbl.TextStrokeTransparency = 0
    lbl.TextStrokeColor3 = Color3.new(0, 0, 0)
    _nameTagBB = bb
end

LocalPlayer.CharacterAdded:Connect(function()
    task.wait(1)
    if Config.Invisible.Enabled  then ToggleInvisible(true)   end
    if Config.BigHead.Enabled    then ToggleBigHead(true)      end
    if Config.Spin.Enabled       then ToggleSpin(true)         end
    if Config.RainbowChar.Enabled then ToggleRainbowChar(true) end
    if Config.TrailFX.Enabled    then ToggleTrailFX(true)      end
    if Config.GhostClone.Enabled then ToggleGhostClone(true)   end
    if Config.NameTag.Enabled    then ToggleNameTag(true)      end
end)

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "KX_KauanXit"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.DisplayOrder = 999

pcall(function()
    ScreenGui.Parent = game:GetService("CoreGui")
end)
if not ScreenGui.Parent then
    ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
end

local ToggleBtn = Instance.new("TextButton", ScreenGui)
ToggleBtn.Size = UDim2.new(0, 48, 0, 48)
ToggleBtn.Position = UDim2.new(0, 10, 0.15, -24)
ToggleBtn.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
ToggleBtn.BorderSizePixel = 0
ToggleBtn.Text = "⚙"
ToggleBtn.TextColor3 = Color3.fromRGB(255, 50, 50)
ToggleBtn.TextSize = 22
ToggleBtn.Font = Enum.Font.GothamBold
ToggleBtn.ZIndex = 100

local ToggleCorner = Instance.new("UICorner", ToggleBtn)
ToggleCorner.CornerRadius = UDim.new(0, 10)

local ToggleStroke = Instance.new("UIStroke", ToggleBtn)
ToggleStroke.Color = Color3.fromRGB(255, 50, 50)
ToggleStroke.Thickness = 1.5

local MainFrame = Instance.new("Frame", ScreenGui)
MainFrame.Size = UDim2.new(0, 480, 0, 440)
MainFrame.Position = UDim2.new(0.5, -240, 0.45, -220)
MainFrame.BackgroundColor3 = Color3.fromRGB(10, 10, 12)
MainFrame.BorderSizePixel = 0
MainFrame.ClipsDescendants = true
MainFrame.Visible = false
MainFrame.ZIndex = 10

local MainCorner = Instance.new("UICorner", MainFrame)
MainCorner.CornerRadius = UDim.new(0, 14)

local MainStroke = Instance.new("UIStroke", MainFrame)
MainStroke.Color = Color3.fromRGB(255, 50, 50)
MainStroke.Thickness = 1.5

local GradientFrame = Instance.new("Frame", MainFrame)
GradientFrame.Size = UDim2.new(0, 4, 1, 0)
GradientFrame.Position = UDim2.new(0, 0, 0, 0)
GradientFrame.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
GradientFrame.BorderSizePixel = 0
GradientFrame.ZIndex = 11

local GradientUI = Instance.new("UIGradient", GradientFrame)
GradientUI.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 50, 50)),
    ColorSequenceKeypoint.new(0.5, Color3.fromRGB(200, 20, 80)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(255, 50, 50)),
})
GradientUI.Rotation = 90

local Header = Instance.new("Frame", MainFrame)
Header.Size = UDim2.new(1, 0, 0, 48)
Header.BackgroundColor3 = Color3.fromRGB(15, 15, 18)
Header.BorderSizePixel = 0
Header.ZIndex = 12

local HeaderLine = Instance.new("Frame", Header)
HeaderLine.Size = UDim2.new(1, 0, 0, 1)
HeaderLine.Position = UDim2.new(0, 0, 1, -1)
HeaderLine.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
HeaderLine.BorderSizePixel = 0
HeaderLine.ZIndex = 13

local TitleLabel = Instance.new("TextLabel", Header)
TitleLabel.Size = UDim2.new(1, -60, 1, 0)
TitleLabel.Position = UDim2.new(0, 14, 0, 0)
TitleLabel.BackgroundTransparency = 1
TitleLabel.Text = "⚡  KAUAN XIT  |  v2.0"
TitleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
TitleLabel.TextSize = 16
TitleLabel.Font = Enum.Font.GothamBold
TitleLabel.TextXAlignment = Enum.TextXAlignment.Left
TitleLabel.ZIndex = 13

local SubLabel = Instance.new("TextLabel", Header)
SubLabel.Size = UDim2.new(1, -60, 0, 14)
SubLabel.Position = UDim2.new(0, 14, 1, -14)
SubLabel.BackgroundTransparency = 1
SubLabel.Text = "Campo de Armas FFA  •  Delta Executor"
SubLabel.TextColor3 = Color3.fromRGB(180, 60, 60)
SubLabel.TextSize = 10
SubLabel.Font = Enum.Font.Gotham
SubLabel.TextXAlignment = Enum.TextXAlignment.Left
SubLabel.ZIndex = 13

local CloseBtn = Instance.new("TextButton", Header)
CloseBtn.Size = UDim2.new(0, 32, 0, 32)
CloseBtn.Position = UDim2.new(1, -42, 0.5, -16)
CloseBtn.BackgroundColor3 = Color3.fromRGB(200, 30, 30)
CloseBtn.BorderSizePixel = 0
CloseBtn.Text = "✕"
CloseBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseBtn.TextSize = 14
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.ZIndex = 14

local CloseCorner = Instance.new("UICorner", CloseBtn)
CloseCorner.CornerRadius = UDim.new(0, 6)

local TabBar, TabContents, activeTab
local Tabs = {}
TabContents = {}

local MinimizeBtn = Instance.new("TextButton", Header)
MinimizeBtn.Size = UDim2.new(0, 32, 0, 32)
MinimizeBtn.Position = UDim2.new(1, -80, 0.5, -16)
MinimizeBtn.BackgroundColor3 = Color3.fromRGB(30, 120, 200)
MinimizeBtn.BorderSizePixel = 0
MinimizeBtn.Text = "▼"
MinimizeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
MinimizeBtn.TextSize = 12
MinimizeBtn.Font = Enum.Font.GothamBold
MinimizeBtn.ZIndex = 14
MinimizeBtn.Visible = false

local MinimizeCorner = Instance.new("UICorner", MinimizeBtn)
MinimizeCorner.CornerRadius = UDim.new(0, 6)

local isMinimized = false
local fullFrameSize = UDim2.new(0, 480, 0, 440)
local miniFrameSize = UDim2.new(0, 300, 0, 48)

MinimizeBtn.MouseButton1Click:Connect(function()
    isMinimized = not isMinimized
    if isMinimized then
        MinimizeBtn.Text = "∧"
        TweenService:Create(MainFrame, TweenInfo.new(0.2, Enum.EasingStyle.Quad), {
            Size = miniFrameSize,
        }):Play()
        if TabBar then TabBar.Visible = false end
        for _, content in pairs(TabContents) do
            content.Visible = false
        end
        GradientFrame.Visible = false
    else
        MinimizeBtn.Text = "▼"
        if TabBar then TabBar.Visible = true end
        GradientFrame.Visible = true
        TweenService:Create(MainFrame, TweenInfo.new(0.25, Enum.EasingStyle.Back), {
            Size = fullFrameSize,
        }):Play()
        task.delay(0.15, function()
            if not isMinimized and activeTab and TabContents[activeTab] then
                TabContents[activeTab].Visible = true
            end
        end)
    end
end)

TabBar = Instance.new("Frame", MainFrame)
TabBar.Size = UDim2.new(1, -16, 0, 34)
TabBar.Position = UDim2.new(0, 9, 0, 54)
TabBar.BackgroundTransparency = 1
TabBar.ZIndex = 12

local TabLayout = Instance.new("UIListLayout", TabBar)
TabLayout.FillDirection = Enum.FillDirection.Horizontal
TabLayout.Padding = UDim.new(0, 5)
TabLayout.SortOrder = Enum.SortOrder.LayoutOrder

local TabNames = {"🎯 Combat", "👁 Visual", "🚀 Move", "⚙ Config", "✨ Fun"}

local function CreateTab(name, order)
    local btn = Instance.new("TextButton", TabBar)
    btn.Size = UDim2.new(0, 84, 1, 0)
    btn.BackgroundColor3 = Color3.fromRGB(22, 22, 26)
    btn.BorderSizePixel = 0
    btn.Text = name
    btn.TextColor3 = Color3.fromRGB(160, 160, 160)
    btn.TextSize = 10
    btn.Font = Enum.Font.GothamBold
    btn.LayoutOrder = order
    btn.ZIndex = 13

    local c = Instance.new("UICorner", btn)
    c.CornerRadius = UDim.new(0, 7)

    local content = Instance.new("ScrollingFrame", MainFrame)
    content.Size = UDim2.new(1, -18, 1, -100)
    content.Position = UDim2.new(0, 9, 0, 98)
    content.BackgroundTransparency = 1
    content.BorderSizePixel = 0
    content.ScrollBarThickness = 3
    content.ScrollBarImageColor3 = Color3.fromRGB(255, 50, 50)
    content.Visible = false
    content.ZIndex = 12
    content.CanvasSize = UDim2.new(0, 0, 0, 0)
    content.AutomaticCanvasSize = Enum.AutomaticSize.Y

    local layout = Instance.new("UIListLayout", content)
    layout.Padding = UDim.new(0, 5)
    layout.SortOrder = Enum.SortOrder.LayoutOrder

    local padding = Instance.new("UIPadding", content)
    padding.PaddingTop = UDim.new(0, 4)

    Tabs[name] = btn
    TabContents[name] = content
    return btn, content
end

local function SwitchTab(name)
    for n, btn in pairs(Tabs) do
        local isActive = (n == name)
        btn.BackgroundColor3 = isActive and Color3.fromRGB(200, 30, 30) or Color3.fromRGB(22, 22, 26)
        btn.TextColor3 = isActive and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(160, 160, 160)
        TabContents[n].Visible = isActive
    end
    activeTab = name
end

for i, name in ipairs(TabNames) do
    local btn, _ = CreateTab(name, i)
    btn.MouseButton1Click:Connect(function() SwitchTab(name) end)
end

SwitchTab("🎯 Combat")

local function CreateToggle(parent, label, icon, desc, callback)
    local row = Instance.new("Frame", parent)
    row.Size = UDim2.new(1, 0, 0, 50)
    row.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
    row.BorderSizePixel = 0
    row.ZIndex = 13

    local corner = Instance.new("UICorner", row)
    corner.CornerRadius = UDim.new(0, 10)

    local iconL = Instance.new("TextLabel", row)
    iconL.Size = UDim2.new(0, 38, 1, 0)
    iconL.BackgroundTransparency = 1
    iconL.Text = icon
    iconL.TextSize = 18
    iconL.Font = Enum.Font.GothamBold
    iconL.TextColor3 = Color3.fromRGB(255, 80, 80)
    iconL.ZIndex = 14

    local textFrame = Instance.new("Frame", row)
    textFrame.Size = UDim2.new(1, -90, 1, 0)
    textFrame.Position = UDim2.new(0, 40, 0, 0)
    textFrame.BackgroundTransparency = 1
    textFrame.ZIndex = 14

    local mainL = Instance.new("TextLabel", textFrame)
    mainL.Size = UDim2.new(1, 0, 0.5, 0)
    mainL.BackgroundTransparency = 1
    mainL.Text = label
    mainL.TextColor3 = Color3.fromRGB(240, 240, 240)
    mainL.TextSize = 13
    mainL.Font = Enum.Font.GothamBold
    mainL.TextXAlignment = Enum.TextXAlignment.Left
    mainL.ZIndex = 14

    local descL = Instance.new("TextLabel", textFrame)
    descL.Size = UDim2.new(1, 0, 0.5, 0)
    descL.Position = UDim2.new(0, 0, 0.5, 0)
    descL.BackgroundTransparency = 1
    descL.Text = desc
    descL.TextColor3 = Color3.fromRGB(110, 110, 120)
    descL.TextSize = 10
    descL.Font = Enum.Font.Gotham
    descL.TextXAlignment = Enum.TextXAlignment.Left
    descL.ZIndex = 14

    local pillBG = Instance.new("Frame", row)
    pillBG.Size = UDim2.new(0, 46, 0, 24)
    pillBG.Position = UDim2.new(1, -56, 0.5, -12)
    pillBG.BackgroundColor3 = Color3.fromRGB(40, 40, 48)
    pillBG.BorderSizePixel = 0
    pillBG.ZIndex = 14

    local pillCorner = Instance.new("UICorner", pillBG)
    pillCorner.CornerRadius = UDim.new(1, 0)

    local pill = Instance.new("Frame", pillBG)
    pill.Size = UDim2.new(0, 18, 0, 18)
    pill.Position = UDim2.new(0, 3, 0.5, -9)
    pill.BackgroundColor3 = Color3.fromRGB(120, 120, 130)
    pill.BorderSizePixel = 0
    pill.ZIndex = 15

    local pillC = Instance.new("UICorner", pill)
    pillC.CornerRadius = UDim.new(1, 0)

    local toggled = false
    local function SetToggle(state)
        toggled = state
        local goal = state and UDim2.new(0, 25, 0.5, -9) or UDim2.new(0, 3, 0.5, -9)
        local colorGoal = state and Color3.fromRGB(255, 50, 50) or Color3.fromRGB(40, 40, 48)
        local pillColorGoal = state and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(120, 120, 130)
        TweenService:Create(pill, TweenInfo.new(0.2), {Position = goal}):Play()
        TweenService:Create(pillBG, TweenInfo.new(0.2), {BackgroundColor3 = colorGoal}):Play()
        TweenService:Create(pill, TweenInfo.new(0.2), {BackgroundColor3 = pillColorGoal}):Play()
        callback(state)
    end

    local clickArea = Instance.new("TextButton", row)
    clickArea.Size = UDim2.new(1, 0, 1, 0)
    clickArea.BackgroundTransparency = 1
    clickArea.Text = ""
    clickArea.ZIndex = 16
    clickArea.MouseButton1Click:Connect(function()
        SetToggle(not toggled)
    end)

    return row, SetToggle
end

local function CreateSlider(parent, label, min, max, default, callback)
    local row = Instance.new("Frame", parent)
    row.Size = UDim2.new(1, 0, 0, 64)
    row.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
    row.BorderSizePixel = 0
    row.ZIndex = 13

    local corner = Instance.new("UICorner", row)
    corner.CornerRadius = UDim.new(0, 10)

    local titleL = Instance.new("TextLabel", row)
    titleL.Size = UDim2.new(1, -70, 0, 22)
    titleL.Position = UDim2.new(0, 12, 0, 6)
    titleL.BackgroundTransparency = 1
    titleL.Text = label
    titleL.TextColor3 = Color3.fromRGB(210, 210, 210)
    titleL.TextSize = 12
    titleL.Font = Enum.Font.GothamBold
    titleL.TextXAlignment = Enum.TextXAlignment.Left
    titleL.ZIndex = 14

    local valL = Instance.new("TextLabel", row)
    valL.Size = UDim2.new(0, 58, 0, 22)
    valL.Position = UDim2.new(1, -68, 0, 6)
    valL.BackgroundTransparency = 1
    valL.Text = tostring(default)
    valL.TextColor3 = Color3.fromRGB(255, 80, 80)
    valL.TextSize = 13
    valL.Font = Enum.Font.GothamBold
    valL.TextXAlignment = Enum.TextXAlignment.Right
    valL.ZIndex = 14

    local minusBtn = Instance.new("TextButton", row)
    minusBtn.Size = UDim2.new(0, 30, 0, 30)
    minusBtn.Position = UDim2.new(0, 10, 1, -38)
    minusBtn.BackgroundColor3 = Color3.fromRGB(35, 35, 42)
    minusBtn.BorderSizePixel = 0
    minusBtn.Text = "−"
    minusBtn.TextColor3 = Color3.fromRGB(255, 80, 80)
    minusBtn.TextSize = 18
    minusBtn.Font = Enum.Font.GothamBold
    minusBtn.ZIndex = 15
    local mc = Instance.new("UICorner", minusBtn) mc.CornerRadius = UDim.new(0, 7)

    local plusBtn = Instance.new("TextButton", row)
    plusBtn.Size = UDim2.new(0, 30, 0, 30)
    plusBtn.Position = UDim2.new(1, -40, 1, -38)
    plusBtn.BackgroundColor3 = Color3.fromRGB(35, 35, 42)
    plusBtn.BorderSizePixel = 0
    plusBtn.Text = "+"
    plusBtn.TextColor3 = Color3.fromRGB(80, 255, 120)
    plusBtn.TextSize = 18
    plusBtn.Font = Enum.Font.GothamBold
    plusBtn.ZIndex = 15
    local pc = Instance.new("UICorner", plusBtn) pc.CornerRadius = UDim.new(0, 7)

    local track = Instance.new("Frame", row)
    track.Size = UDim2.new(1, -58, 0, 8)
    track.Position = UDim2.new(0, 46, 1, -34)
    track.BackgroundColor3 = Color3.fromRGB(35, 35, 42)
    track.BorderSizePixel = 0
    track.ZIndex = 14
    local trackCorner = Instance.new("UICorner", track)
    trackCorner.CornerRadius = UDim.new(1, 0)

    local fill = Instance.new("Frame", track)
    local initPct = (default - min) / (max - min)
    fill.Size = UDim2.new(initPct, 0, 1, 0)
    fill.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
    fill.BorderSizePixel = 0
    fill.ZIndex = 15
    local fillCorner = Instance.new("UICorner", fill)
    fillCorner.CornerRadius = UDim.new(1, 0)

    local knob = Instance.new("Frame", track)
    knob.Size = UDim2.new(0, 20, 0, 20)
    knob.Position = UDim2.new(initPct, -10, 0.5, -10)
    knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    knob.BorderSizePixel = 0
    knob.ZIndex = 16
    local knobC = Instance.new("UICorner", knob)
    knobC.CornerRadius = UDim.new(1, 0)

    local currentVal = default

    local function SetValue(v)
        currentVal = math.clamp(v, min, max)
        local pct = (currentVal - min) / (max - min)
        fill.Size = UDim2.new(pct, 0, 1, 0)
        knob.Position = UDim2.new(pct, -10, 0.5, -10)
        valL.Text = tostring(currentVal)
        callback(currentVal)
    end

    local minusHold = false
    minusBtn.MouseButton1Down:Connect(function()
        minusHold = true
        task.spawn(function()
            while minusHold do
                SetValue(currentVal - 1)
                task.wait(0.1)
            end
        end)
    end)
    minusBtn.MouseButton1Up:Connect(function() minusHold = false end)
    minusBtn.TouchLongPress:Connect(function() end)
    minusBtn.InputEnded:Connect(function() minusHold = false end)

    local plusHold = false
    plusBtn.MouseButton1Down:Connect(function()
        plusHold = true
        task.spawn(function()
            while plusHold do
                SetValue(currentVal + 1)
                task.wait(0.1)
            end
        end)
    end)
    plusBtn.MouseButton1Up:Connect(function() plusHold = false end)
    plusBtn.InputEnded:Connect(function() plusHold = false end)

    local sliderDragging = false

    local function UpdateFromPos(posX)
        local abs = track.AbsolutePosition
        local size = track.AbsoluteSize
        local pct = math.clamp((posX - abs.X) / size.X, 0, 1)
        SetValue(math.floor(min + (max - min) * pct))
    end

    track.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch
        or input.UserInputType == Enum.UserInputType.MouseButton1 then
            sliderDragging = true
            UpdateFromPos(input.Position.X)
        end
    end)
    knob.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch
        or input.UserInputType == Enum.UserInputType.MouseButton1 then
            sliderDragging = true
        end
    end)

    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch
        or input.UserInputType == Enum.UserInputType.MouseButton1 then
            sliderDragging = false
            plusHold = false
            minusHold = false
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if sliderDragging and (
            input.UserInputType == Enum.UserInputType.MouseMovement or
            input.UserInputType == Enum.UserInputType.Touch
        ) then
            UpdateFromPos(input.Position.X)
        end
    end)

    return row
end

local function CreateColorPicker(parent, label, callback)
    local colors = {
        {255, 50, 50}, {50, 200, 255}, {50, 255, 100},
        {255, 200, 50}, {200, 50, 255}, {255, 255, 255},
    }
    local row = Instance.new("Frame", parent)
    row.Size = UDim2.new(1, 0, 0, 54)
    row.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
    row.BorderSizePixel = 0
    row.ZIndex = 13

    local corner = Instance.new("UICorner", row)
    corner.CornerRadius = UDim.new(0, 10)

    local lbl = Instance.new("TextLabel", row)
    lbl.Size = UDim2.new(1, 0, 0, 22)
    lbl.Position = UDim2.new(0, 12, 0, 4)
    lbl.BackgroundTransparency = 1
    lbl.Text = label
    lbl.TextColor3 = Color3.fromRGB(210, 210, 210)
    lbl.TextSize = 12
    lbl.Font = Enum.Font.GothamBold
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.ZIndex = 14

    local swatchRow = Instance.new("Frame", row)
    swatchRow.Size = UDim2.new(1, -24, 0, 22)
    swatchRow.Position = UDim2.new(0, 12, 1, -28)
    swatchRow.BackgroundTransparency = 1
    swatchRow.ZIndex = 14

    local swatchLayout = Instance.new("UIListLayout", swatchRow)
    swatchLayout.FillDirection = Enum.FillDirection.Horizontal
    swatchLayout.Padding = UDim.new(0, 6)

    for _, c in ipairs(colors) do
        local swatch = Instance.new("TextButton", swatchRow)
        swatch.Size = UDim2.new(0, 22, 0, 22)
        swatch.BackgroundColor3 = Color3.fromRGB(c[1], c[2], c[3])
        swatch.BorderSizePixel = 0
        swatch.Text = ""
        swatch.ZIndex = 15

        local sc = Instance.new("UICorner", swatch)
        sc.CornerRadius = UDim.new(0, 5)

        swatch.MouseButton1Click:Connect(function()
            callback(Color3.fromRGB(c[1], c[2], c[3]))
        end)
    end

    return row
end

local function CreateSection(parent, title)
    local sect = Instance.new("Frame", parent)
    sect.Size = UDim2.new(1, 0, 0, 22)
    sect.BackgroundTransparency = 1
    sect.ZIndex = 13

    local lbl = Instance.new("TextLabel", sect)
    lbl.Size = UDim2.new(0.6, 0, 1, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text = "  " .. title:upper()
    lbl.TextColor3 = Color3.fromRGB(255, 50, 50)
    lbl.TextSize = 10
    lbl.Font = Enum.Font.GothamBold
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.ZIndex = 14

    local line = Instance.new("Frame", sect)
    line.Size = UDim2.new(1, 0, 0, 1)
    line.Position = UDim2.new(0, 0, 1, -1)
    line.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
    line.BorderSizePixel = 0
    line.ZIndex = 14

    return sect
end

local combatContent = TabContents["🎯 Combat"]

CreateSection(combatContent, "⚡ Suavidade do Aimbot")

local smoothPresetRow = Instance.new("Frame", combatContent)
smoothPresetRow.Size = UDim2.new(1, 0, 0, 36)
smoothPresetRow.BackgroundTransparency = 1
smoothPresetRow.ZIndex = 13
local smoothLayout = Instance.new("UIListLayout", smoothPresetRow)
smoothLayout.FillDirection = Enum.FillDirection.Horizontal
smoothLayout.SortOrder = Enum.SortOrder.LayoutOrder
smoothLayout.Padding = UDim.new(0, 5)

local presets = {
    { label = "🐌 Suave",  val = 0.30, color = Color3.fromRGB(50,200,255)  },
    { label = "⚡ Médio",  val = 0.15, color = Color3.fromRGB(255,200,50)  },
    { label = "🎯 Rápido", val = 0.05, color = Color3.fromRGB(255,100,50)  },
    { label = "💀 Snap",   val = 0.01, color = Color3.fromRGB(255,50,50)   },
}
for _, p in ipairs(presets) do
    local btn = Instance.new("TextButton", smoothPresetRow)
    btn.Size = UDim2.new(0.23, 0, 1, 0)
    btn.BackgroundColor3 = Color3.fromRGB(25, 25, 32)
    btn.Text = p.label
    btn.TextColor3 = p.color
    btn.TextSize = 10
    btn.Font = Enum.Font.GothamBold
    btn.BorderSizePixel = 0
    btn.ZIndex = 14
    local bc = Instance.new("UICorner", btn) bc.CornerRadius = UDim.new(0, 8)
    local bs = Instance.new("UIStroke", btn)
    bs.Color = p.color bs.Thickness = 1
    btn.MouseButton1Click:Connect(function()
        Config.Aimbot.Smoothness  = p.val
        Config.HumanAim.Speed     = p.val
        TweenService:Create(btn, TweenInfo.new(0.1), {
            BackgroundColor3 = p.color
        }):Play()
        task.delay(0.3, function()
            TweenService:Create(btn, TweenInfo.new(0.2), {
                BackgroundColor3 = Color3.fromRGB(25,25,32)
            }):Play()
        end)
    end)
end

CreateSlider(combatContent, "Suavidade Precisa (1-50)", 1, 50, 15, function(val)
    Config.Aimbot.Smoothness = val / 100
    Config.HumanAim.Speed    = val / 100
end)

CreateSection(combatContent, "🎯 Aimbot")
CreateToggle(combatContent, "Aimbot", "🎯", "Auto-mira no inimigo mais próximo do centro", function(state)
    Config.Aimbot.Enabled = state
end)
CreateToggle(combatContent, "Modo: Ao Atirar", "🔫", "Só mira enquanto você pressiona o botão de tiro", function(state)
    Config.Aimbot.OnShoot = state
end)
CreateSlider(combatContent, "FOV do Aimbot (raio px)", 30, 500, 150, function(val)
    Config.Aimbot.FOV = val
    if Config.FOVCircle.Enabled then
        Config.FOVCircle.Radius = val
    end
end)

CreateSection(combatContent, "🧠 Mira Humana")
CreateToggle(combatContent, "Mira Humana (ao atirar)", "🧠", "Foca no inimigo como um player real: começa devagar e acelera ao chegar no alvo", function(state)
    Config.HumanAim.Enabled = state
    Config.HumanAim._phase  = 0
end)
CreateSlider(combatContent, "Velocidade da Mira Humana", 1, 20, 7, function(val)
    Config.HumanAim.Speed = val / 100
end)
CreateSlider(combatContent, "Tremor de Mão (0 = sem tremor)", 0, 15, 6, function(val)
    Config.HumanAim.JitterAmt = val / 1000
end)

CreateSection(combatContent, "⭕ Círculo de FOV")
CreateToggle(combatContent, "Mostrar Círculo FOV", "⭕", "Círculo na tela mostrando a área do aimbot", function(state)
    Config.FOVCircle.Enabled = state
    if not state then FOVCircleDraw.Visible = false end
end)
CreateSlider(combatContent, "Tamanho do Círculo (raio)", 30, 500, 150, function(val)
    Config.FOVCircle.Radius = val
    Config.Aimbot.FOV = val
end)

CreateSection(combatContent, "🎮 Visual de Combate")
CreateToggle(combatContent, "Hit Marker ✕", "✕", "Aparece um × vermelho na tela quando acerta um inimigo", function(state)
    Config.HitMarker.Enabled = state
end)
CreateToggle(combatContent, "Contador de Kills 💀", "💀", "Mostra quantos inimigos você eliminou", function(state)
    Config.KillCounter.Enabled = state
    if not state then KillLabel.Visible = false end
end)
CreateToggle(combatContent, "Mira Customizada ✚", "✚", "Desenha uma mira em cruz na tela", function(state)
    Config.CustomCrosshair.Enabled = state
end)
CreateSlider(combatContent, "Tamanho da Mira", 4, 30, 10, function(val)
    Config.CustomCrosshair.Size = val
end)
CreateSlider(combatContent, "Espaço da Mira (gap)", 1, 12, 3, function(val)
    Config.CustomCrosshair.Gap = val
end)

CreateSection(combatContent, "🔫 Armas")
CreateToggle(combatContent, "Munição Infinita", "🔫", "Nunca fica sem balas", function(state)
    Config.InfiniteAmmo.Enabled = state
end)
CreateToggle(combatContent, "Sem Recarga", "🔄", "Recarga instantânea e ilimitada", function(state)
    Config.NoReload.Enabled = state
    Config.FastReload.OriginalTimes = {}
    PatchTools()
end)
CreateToggle(combatContent, "Recarga Rápida", "⚡🔄", "Recarrega muito mais rápido sem ser instantâneo", function(state)
    Config.FastReload.Enabled = state
    Config.FastReload.OriginalTimes = {}
    PatchTools()
end)
CreateSlider(combatContent, "Velocidade de Recarga (x)", 2, 10, 3, function(val)
    Config.FastReload.Speed = val
    Config.FastReload.OriginalTimes = {}
    if Config.FastReload.Enabled then PatchTools() end
end)
CreateToggle(combatContent, "Tiro Rápido ⚡500%", "⚡", "FireRate ÷ Multiplier | 5x = 500% mais rápido", function(state)
    Config.FastShoot.Enabled = state
    OriginalFireRates = {}
    ApplyFastShoot()
end)
CreateSlider(combatContent, "Multiplicador de Cadência (x)", 1, 10, 5, function(val)
    Config.FastShoot.Multiplier = val
    if Config.FastShoot.Enabled then ApplyFastShoot() end
end)

CreateSection(combatContent, "❤ Sobrevivência")
CreateToggle(combatContent, "Vida Infinita", "❤️", "HP sempre no máximo automaticamente", function(state)
    ToggleInfiniteHealth(state)
end)
CreateToggle(combatContent, "Headshot Infinito ♾️", "🎯", "Todo tiro vira acerto na cabeça automaticamente", function(state)
    ToggleInfiniteHeadshot(state)
end)

local visualContent = TabContents["👁 Visual"]

CreateSection(visualContent, "ESP / Wallhack")
CreateToggle(visualContent, "ESP Ativado", "👁", "Mostra inimigos através das paredes", function(state)
    ToggleESP(state)
end)
CreateToggle(visualContent, "Mostrar Nome", "🏷", "Exibe o nome do jogador", function(state)
    Config.ESP.ShowName = state
end)
CreateToggle(visualContent, "Mostrar Vida", "❤", "Barra de vida do inimigo", function(state)
    Config.ESP.ShowHealth = state
end)
CreateToggle(visualContent, "Caixa (Box)", "📦", "Contorno ao redor do personagem", function(state)
    Config.ESP.ShowBox = state
end)
CreateToggle(visualContent, "Line ESP", "📏", "Linha do chão até cada inimigo na tela", function(state)
    Config.ESP.ShowLine = state
end)
CreateToggle(visualContent, "Holograma 3D", "🔷", "Esqueleto holográfico com halo nos inimigos", function(state)
    Config.ESP.ShowHologram = state
    if not state then
        for _, player in ipairs(Players:GetPlayers()) do
            RemoveHologram(player)
        end
    end
end)
CreateSection(visualContent, "Cores do ESP")
CreateColorPicker(visualContent, "🎨 Cor do ESP / Lines", function(color)
    Config.ESP.Color = color
    for _, line in pairs(LineESPLines) do
        pcall(function() line.Color = color end)
    end
end)

CreateSection(visualContent, "🌈 Visuais Extras")
CreateToggle(visualContent, "Rainbow ESP 🌈", "🌈", "ESP com cor animada em arco-íris (sobrepõe a cor manual)", function(state)
    Config.RainbowESP.Enabled = state
end)
CreateToggle(visualContent, "Wallhack 2D (Box)", "📦", "Caixa 2D ao redor dos inimigos mesmo atrás de paredes", function(state)
    Config.Wallhack2D.Enabled = state
end)

CreateSection(visualContent, "📷 Câmera")
CreateToggle(visualContent, "FOV Largo 👁", "👁", "Aumenta o campo de visão da câmera", function(state)
    Config.CameraFOV.Enabled = state
    ApplyCameraFOV()
end)
CreateSlider(visualContent, "Campo de Visão (FOV)", 60, 130, 90, function(val)
    Config.CameraFOV.Value = val
    if Config.CameraFOV.Enabled then ApplyCameraFOV() end
end)
CreateToggle(visualContent, "Zoom da Câmera 🔭", "🔭", "Fixa a distância da câmera (aproxima o personagem)", function(state)
    Config.CameraZoom.Enabled = state
    ApplyCameraZoom()
end)
CreateSlider(visualContent, "Distância da Câmera", 1, 50, 5, function(val)
    Config.CameraZoom.Value = val
    if Config.CameraZoom.Enabled then ApplyCameraZoom() end
end)
CreateToggle(visualContent, "Full Bright ☀", "☀", "Ilumina o mapa completamente — sem sombras nem escuridão", function(state)
    ToggleFullBright(state)
end)
CreateSlider(visualContent, "Intensidade da Luz", 1, 10, 3, function(val)
    Config.FullBright.Level = val
    if Config.FullBright.Enabled then ToggleFullBright(true) end
end)

CreateSection(visualContent, "📊 HUD / Indicadores")
CreateToggle(visualContent, "FPS Display 📊", "📊", "Mostra o FPS em tempo real no canto da tela", function(state)
    Config.FPSDisplay.Enabled = state
    if not state then FPSLabel.Visible = false end
end)
CreateToggle(visualContent, "Ping Display 📡", "📡", "Mostra o ping/latência em tempo real", function(state)
    Config.PingDisplay.Enabled = state
    if not state then PingLabel.Visible = false end
end)

CreateSection(visualContent, "👤 Personagem")
CreateToggle(visualContent, "Tamanho do Player 🔵", "🔵", "Altera o tamanho do seu personagem", function(state)
    Config.PlayerSize.Enabled = state
    ApplyPlayerSize()
end)
CreateSlider(visualContent, "Escala do Player (%)", 50, 200, 100, function(val)
    Config.PlayerSize.Value = val
    if Config.PlayerSize.Enabled then ApplyPlayerSize() end
end)

local moveContent = TabContents["🚀 Move"]

CreateSection(moveContent, "✈ Locomoção")
CreateToggle(moveContent, "Voar (Fly)", "🚀", "WASD para voar | Space/Ctrl altura", function(state)
    ToggleFly(state)
end)
CreateSlider(moveContent, "Velocidade de Voo", 10, 200, 50, function(val)
    Config.Fly.Speed = val
end)
CreateToggle(moveContent, "Speed Hack", "⚡", "Aumenta a velocidade de movimento", function(state)
    ToggleSpeed(state)
end)
CreateSlider(moveContent, "Velocidade do Player", 16, 200, 50, function(val)
    Config.Speed.Value = val
    if Config.Speed.Enabled then ToggleSpeed(true) end
end)
CreateToggle(moveContent, "Auto Sprint 🏃", "🏃", "Sempre em velocidade de corrida sem precisar apertar nada", function(state)
    ToggleAutoSprint(state)
end)
CreateSlider(moveContent, "Velocidade do Sprint", 18, 50, 24, function(val)
    Config.AutoSprint.Value = val
end)

local boostRow = Instance.new("Frame", moveContent)
boostRow.Size = UDim2.new(1, 0, 0, 46)
boostRow.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
boostRow.BorderSizePixel = 0
boostRow.ZIndex = 13
local brc = Instance.new("UICorner", boostRow) brc.CornerRadius = UDim.new(0, 10)
local bs2 = Instance.new("UIStroke", boostRow)
bs2.Color = Color3.fromRGB(255,100,50) bs2.Thickness = 1

local boostBtn = Instance.new("TextButton", boostRow)
boostBtn.Size = UDim2.new(1, -16, 1, -12)
boostBtn.Position = UDim2.new(0, 8, 0, 6)
boostBtn.BackgroundColor3 = Color3.fromRGB(255,80,30)
boostBtn.Text = "⚡ SEGURAR = TURBO SPEED"
boostBtn.TextColor3 = Color3.fromRGB(255,255,255)
boostBtn.TextSize = 13
boostBtn.Font = Enum.Font.GothamBold
boostBtn.BorderSizePixel = 0
boostBtn.ZIndex = 14
local bbc = Instance.new("UICorner", boostBtn) bbc.CornerRadius = UDim.new(0, 8)

boostBtn.MouseButton1Down:Connect(function() SetSpeedBoost(true) end)
boostBtn.MouseButton1Up:Connect(function() SetSpeedBoost(false) end)
boostBtn.InputEnded:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.Touch then SetSpeedBoost(false) end
end)
boostBtn.InputBegan:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.Touch then SetSpeedBoost(true) end
end)

CreateSlider(moveContent, "Força do Turbo Speed (+x5)", 1, 20, 5, function(val)
    Config.SpeedBoost.Value = val
end)

CreateSection(moveContent, "🦘 Pulo")
CreateToggle(moveContent, "Super Pulo", "🦘", "Aumenta a altura do pulo", function(state)
    Config.JumpPower.Enabled = state
    ApplyJumpPower()
end)
CreateSlider(moveContent, "Altura do Pulo", 50, 400, 120, function(val)
    Config.JumpPower.Value = val
    if Config.JumpPower.Enabled then ApplyJumpPower() end
end)
CreateToggle(moveContent, "Pulo Infinito ♾", "☁", "Pode pular no ar quantas vezes quiser", function(state)
    ToggleInfiniteJump(state)
end)

CreateSection(moveContent, "🧱 Física")
CreateToggle(moveContent, "Noclip 👻", "👻", "Atravessa paredes e chão livremente", function(state)
    ToggleNoclip(state)
end)
CreateToggle(moveContent, "Sem Ragdoll", "🧍", "Não tomba ao tomar dano explosivo", function(state)
    ToggleAntiRagdoll(state)
end)
CreateToggle(moveContent, "Sem Dano de Queda", "🪂", "Não toma dano ao cair de alturas grandes", function(state)
    ToggleNoFallDamage(state)
end)
CreateToggle(moveContent, "Gravidade Baixa 🌙", "🌙", "Reduz a gravidade do mundo — pula mais alto e cai devagar", function(state)
    Config.Gravity.Enabled = state
    ApplyGravity()
end)
CreateSlider(moveContent, "Força da Gravidade", 5, 196, 20, function(val)
    Config.Gravity.Value = val
    if Config.Gravity.Enabled then ApplyGravity() end
end)
CreateToggle(moveContent, "Teleporte ao Inimigo 🌀", "🌀", "Teleporta até o inimigo mais próximo de você", function(state)
    if state then
        local msg = TeleportToNearest()
        task.delay(0.2, function()
            Config.TeleportNearest.Enabled = false
        end)
    end
end)

local configContent = TabContents["⚙ Config"]

CreateSection(configContent, "🛠 Utilidades")
CreateToggle(configContent, "Anti-AFK ✅", "⏱", "Evita ser expulso por inatividade automaticamente", function(state)
    ToggleAntiAFK(state)
end)
CreateToggle(configContent, "Auto Respawn 🔄", "🔄", "Respawna automaticamente após morrer", function(state)
    ToggleAutoRespawn(state)
end)

CreateSection(configContent, "Anti-Ban")

local AntiBan = {
    SpeedMask      = false,
    GhostMode      = false,
    AntiLog        = false,
    FakeLatency    = false,
    _conns         = {},
}

local function AB_SpeedMask(state)
    AntiBan.SpeedMask = state
    for i, c in ipairs(AntiBan._conns) do
        if c._tag == "speed" then
            pcall(function() c:Disconnect() end)
            table.remove(AntiBan._conns, i)
            break
        end
    end
    if not state then return end
    task.spawn(function()
        while AntiBan.SpeedMask do
            pcall(function()
                local char = LocalPlayer.Character
                local hum  = char and char:FindFirstChildOfClass("Humanoid")
                if not hum then return end
                local base = Config.Speed.Enabled and Config.Speed.Value or 16
                hum.WalkSpeed  = base + (math.random() * 3 - 1.5)
                hum.JumpPower  = 50 + (math.random() * 4 - 2)
            end)
            task.wait(0.3 + math.random() * 0.9)
        end
    end)
end

local _origGuiName = "KX_KauanXit"
local function AB_GhostMode(state)
    AntiBan.GhostMode = state

    pcall(function()
        local pg = LocalPlayer:FindFirstChildOfClass("PlayerGui")
        if not pg then return end
        local sg = pg:FindFirstChild(_origGuiName)
            or pg:FindFirstChild("KX_KauanXit")
        if sg then
            sg.Name = state
                and ("RobloxGui_" .. string.format("%x", math.random(0xAAAA, 0xFFFF)))
                or  _origGuiName
        end
    end)

    pcall(function()
        local targets = {"AntiCheat","anticheat","Anti_Cheat","CheatDetect",
                         "ExploitDetect","SpeedCheck","TeleportCheck","Monitor"}
        local function DisableIn(folder)
            if not folder then return end
            for _, v in ipairs(folder:GetDescendants()) do
                if v:IsA("LocalScript") then
                    for _, t in ipairs(targets) do
                        if v.Name:lower():find(t:lower()) then
                            pcall(function() v.Disabled = state end)
                        end
                    end
                end
            end
        end
        DisableIn(LocalPlayer:FindFirstChild("PlayerGui"))
        DisableIn(LocalPlayer:FindFirstChild("PlayerScripts"))
    end)

    pcall(function()
        local pg = LocalPlayer:FindFirstChildOfClass("PlayerGui")
        if not pg then return end
        for _, v in ipairs(pg:GetDescendants()) do
            if v:IsA("LocalScript") then
                pcall(function()
                    local env = getfenv(v)
                    local flags = {
                        "isCheating","IsCheating","cheating","Cheating",
                        "exploiting","Exploiting","isExploiting","IsExploiting",
                        "speedHack","SpeedHack","flagged","Flagged",
                        "teleported","Teleported","suspicious","Suspicious",
                    }
                    for _, k in ipairs(flags) do
                        if type(env[k]) == "boolean" then env[k] = false end
                    end
                end)
            end
        end
    end)
end

local _origFireServer = nil
local _origInvokeServer = nil
local function AB_AntiLog(state)
    AntiBan.AntiLog = state
    if state then
        pcall(function()
            local RE = Instance.new("RemoteEvent") 
            local mt = getrawmetatable and getrawmetatable(RE)
            if mt then
                setreadonly(mt, false)
                local origFire = mt.FireServer
                _origFireServer = origFire
                mt.FireServer = function(self, ...)
                    local n = self.Name:lower()
                    local blocked = {"report","cheat","exploit","flag","ban",
                                     "kick","detect","hack","anticheat","suspicious"}
                    for _, b in ipairs(blocked) do
                        if n:find(b) then return end 
                    end
                    return origFire(self, ...)
                end
                setreadonly(mt, true)
            end
            RE:Destroy()
        end)
        print("✅ [AB] Anti-Log ativado — remotes de report bloqueadas")
    else
        pcall(function()
            if _origFireServer then
                local RE = Instance.new("RemoteEvent")
                local mt = getrawmetatable(RE)
                setreadonly(mt, false)
                mt.FireServer = _origFireServer
                setreadonly(mt, true)
                RE:Destroy()
                _origFireServer = nil
            end
        end)
        print("🔄 [AB] Anti-Log desativado")
    end
end

local _fakeLatConn = nil
local _lastFakePos = nil
local function AB_FakeLatency(state)
    AntiBan.FakeLatency = state
    if _fakeLatConn then _fakeLatConn:Disconnect() _fakeLatConn = nil end
    _lastFakePos = nil
    if not state then return end

    _fakeLatConn = RunService.Heartbeat:Connect(function()
        if not AntiBan.FakeLatency then return end
        pcall(function()
            local char = LocalPlayer.Character
            local root = char and char:FindFirstChild("HumanoidRootPart")
            if not root then return end
            if not _lastFakePos then _lastFakePos = root.Position end
            local jitter = Vector3.new(
                (math.random() - 0.5) * 0.04,
                0,
                (math.random() - 0.5) * 0.04
            )
            if root.AssemblyLinearVelocity.Magnitude < 0.1 then
                root.AssemblyLinearVelocity = root.AssemblyLinearVelocity + jitter
            end
        end)
    end)
    print("✅ [AB] Latência simulada ativada")
end

CreateToggle(configContent, "Mascarar Velocidade", "🎭", "Varia WalkSpeed/JumpPower em intervalos aleatórios p/ não ser detectado", function(state)
    AB_SpeedMask(state)
end)
CreateToggle(configContent, "Modo Fantasma", "👻", "Oculta GUI, desativa scripts de anti-cheat e zera flags de detecção", function(state)
    AB_GhostMode(state)
end)
CreateToggle(configContent, "Bloquear Reports", "🔇", "Intercepta RemoteEvents de report/ban e silencia antes de chegar ao servidor", function(state)
    AB_AntiLog(state)
end)
CreateToggle(configContent, "Simular Latência", "📡", "Adiciona jitter na velocidade registrada para emular ping normal de rede", function(state)
    AB_FakeLatency(state)
end)

CreateSection(configContent, "Otimização")

local optActive = false
local _, optSetToggle = CreateToggle(configContent, "Otimizar Jogo", "⚡", "Ativa todas as otimizações de FPS de uma vez", function(state)
    if state == optActive then return end
    optActive = state

    if not state then
        OPT_ToggleAll(false)
        return
    end

    local ScreenGui_OPT = Instance.new("ScreenGui")
    ScreenGui_OPT.Name = "KX_OptLoading"
    ScreenGui_OPT.ResetOnSpawn = false
    ScreenGui_OPT.DisplayOrder = 9999
    ScreenGui_OPT.IgnoreGuiInset = true
    pcall(function() ScreenGui_OPT.Parent = game:GetService("CoreGui") end)
    if not ScreenGui_OPT.Parent then
        ScreenGui_OPT.Parent = LocalPlayer:WaitForChild("PlayerGui")
    end

    local overlay = Instance.new("Frame", ScreenGui_OPT)
    overlay.Size = UDim2.new(1, 0, 1, 0)
    overlay.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    overlay.BackgroundTransparency = 0.35
    overlay.BorderSizePixel = 0
    overlay.ZIndex = 1

    local card = Instance.new("Frame", ScreenGui_OPT)
    card.Size = UDim2.new(0, 320, 0, 200)
    card.Position = UDim2.new(0.5, -160, 0.5, -100)
    card.BackgroundColor3 = Color3.fromRGB(10, 10, 13)
    card.BorderSizePixel = 0
    card.ZIndex = 2
    local _cc = Instance.new("UICorner", card) _cc.CornerRadius = UDim.new(0, 16)
    local cardS = Instance.new("UIStroke", card)
    cardS.Color = Color3.fromRGB(255, 50, 50) cardS.Thickness = 1.8

    local cardTop = Instance.new("Frame", card)
    cardTop.Size = UDim2.new(1, 0, 0, 4)
    cardTop.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
    cardTop.BorderSizePixel = 0
    cardTop.ZIndex = 3
    local _ctc = Instance.new("UICorner", cardTop) _ctc.CornerRadius = UDim.new(0, 16)

    local iconLbl = Instance.new("TextLabel", card)
    iconLbl.Size = UDim2.new(1, 0, 0, 44)
    iconLbl.Position = UDim2.new(0, 0, 0, 14)
    iconLbl.BackgroundTransparency = 1
    iconLbl.Text = "⚡"
    iconLbl.TextSize = 32
    iconLbl.Font = Enum.Font.GothamBold
    iconLbl.ZIndex = 3

    local titleLbl = Instance.new("TextLabel", card)
    titleLbl.Size = UDim2.new(1, -20, 0, 22)
    titleLbl.Position = UDim2.new(0, 10, 0, 60)
    titleLbl.BackgroundTransparency = 1
    titleLbl.Text = "Aplicando Otimização"
    titleLbl.TextColor3 = Color3.fromRGB(255, 255, 255)
    titleLbl.TextSize = 16
    titleLbl.Font = Enum.Font.GothamBold
    titleLbl.ZIndex = 3

    local subLbl = Instance.new("TextLabel", card)
    subLbl.Size = UDim2.new(1, -20, 0, 18)
    subLbl.Position = UDim2.new(0, 10, 0, 84)
    subLbl.BackgroundTransparency = 1
    subLbl.Text = "Aguarde 20 segundos..."
    subLbl.TextColor3 = Color3.fromRGB(160, 160, 170)
    subLbl.TextSize = 12
    subLbl.Font = Enum.Font.Gotham
    subLbl.ZIndex = 3

    local timerLbl = Instance.new("TextLabel", card)
    timerLbl.Size = UDim2.new(1, 0, 0, 36)
    timerLbl.Position = UDim2.new(0, 0, 0, 106)
    timerLbl.BackgroundTransparency = 1
    timerLbl.Text = "20"
    timerLbl.TextColor3 = Color3.fromRGB(255, 50, 50)
    timerLbl.TextSize = 28
    timerLbl.Font = Enum.Font.GothamBold
    timerLbl.ZIndex = 3

    local barBG = Instance.new("Frame", card)
    barBG.Size = UDim2.new(1, -30, 0, 8)
    barBG.Position = UDim2.new(0, 15, 0, 152)
    barBG.BackgroundColor3 = Color3.fromRGB(30, 30, 38)
    barBG.BorderSizePixel = 0
    barBG.ZIndex = 3
    local _bbc = Instance.new("UICorner", barBG) _bbc.CornerRadius = UDim.new(1, 0)

    local barFill = Instance.new("Frame", barBG)
    barFill.Size = UDim2.new(0, 0, 1, 0)
    barFill.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
    barFill.BorderSizePixel = 0
    barFill.ZIndex = 4
    local _bfc = Instance.new("UICorner", barFill) _bfc.CornerRadius = UDim.new(1, 0)

    local statusLbl = Instance.new("TextLabel", card)
    statusLbl.Size = UDim2.new(1, -20, 0, 16)
    statusLbl.Position = UDim2.new(0, 10, 0, 168)
    statusLbl.BackgroundTransparency = 1
    statusLbl.Text = "Iniciando..."
    statusLbl.TextColor3 = Color3.fromRGB(100, 100, 110)
    statusLbl.TextSize = 10
    statusLbl.Font = Enum.Font.Gotham
    statusLbl.ZIndex = 3

    local steps = {
        {t=0,  msg="Removendo sombras..."},
        {t=3,  msg="Desativando efeitos visuais..."},
        {t=6,  msg="Reduzindo qualidade de render..."},
        {t=9,  msg="Limpando partículas e skybox..."},
        {t=12, msg="Aplicando LOD agressivo..."},
        {t=15, msg="Ajustando iluminação ambiente..."},
        {t=18, msg="Finalizando otimizações..."},
    }

    OPT_ToggleAll(true)

    task.spawn(function()
        local total = 20
        for elapsed = 0, total do
            if not optActive then break end
            local remaining = total - elapsed
            timerLbl.Text = tostring(remaining)
            local pct = elapsed / total
            TweenService:Create(barFill, TweenInfo.new(0.9, Enum.EasingStyle.Linear), {
                Size = UDim2.new(pct, 0, 1, 0)
            }):Play()
            for i = #steps, 1, -1 do
                if elapsed >= steps[i].t then
                    statusLbl.Text = steps[i].msg
                    break
                end
            end
            task.wait(1)
        end

        if not optActive then
            ScreenGui_OPT:Destroy()
            return
        end

        barFill.Size = UDim2.new(1, 0, 1, 0)
        timerLbl.Text = "✅"
        timerLbl.TextColor3 = Color3.fromRGB(80, 255, 100)
        titleLbl.Text = "Otimização Aplicada!"
        titleLbl.TextColor3 = Color3.fromRGB(80, 255, 100)
        subLbl.Text = "FPS melhorado com sucesso"
        subLbl.TextColor3 = Color3.fromRGB(80, 200, 100)
        statusLbl.Text = "✅ Todas as otimizações ativas"
        statusLbl.TextColor3 = Color3.fromRGB(80, 255, 100)
        cardS.Color = Color3.fromRGB(50, 200, 50)
        cardTop.BackgroundColor3 = Color3.fromRGB(50, 200, 50)
        barFill.BackgroundColor3 = Color3.fromRGB(50, 200, 50)

        task.wait(2.5)
        TweenService:Create(overlay, TweenInfo.new(0.4), {BackgroundTransparency = 1}):Play()
        TweenService:Create(card, TweenInfo.new(0.4), {
            BackgroundTransparency = 1,
            Position = UDim2.new(0.5, -160, 0.6, -100)
        }):Play()
        task.wait(0.4)
        ScreenGui_OPT:Destroy()
    end)
end)

local bannerFrame = Instance.new("Frame", configContent)
bannerFrame.Size = UDim2.new(1, 0, 0, 80)
bannerFrame.BackgroundColor3 = Color3.fromRGB(14, 14, 18)
bannerFrame.BorderSizePixel = 0
bannerFrame.ZIndex = 13
local bannerCorner = Instance.new("UICorner", bannerFrame)
bannerCorner.CornerRadius = UDim.new(0, 12)
local bannerStroke = Instance.new("UIStroke", bannerFrame)
bannerStroke.Color = Color3.fromRGB(255, 50, 50)
bannerStroke.Thickness = 1.2

local bannerAccent = Instance.new("Frame", bannerFrame)
bannerAccent.Size = UDim2.new(0, 4, 1, -16)
bannerAccent.Position = UDim2.new(0, 0, 0, 8)
bannerAccent.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
bannerAccent.BorderSizePixel = 0
bannerAccent.ZIndex = 14
local baCorner = Instance.new("UICorner", bannerAccent)
baCorner.CornerRadius = UDim.new(1, 0)

local avatarIcon = Instance.new("TextLabel", bannerFrame)
avatarIcon.Size = UDim2.new(0, 52, 0, 52)
avatarIcon.Position = UDim2.new(0, 14, 0.5, -26)
avatarIcon.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
avatarIcon.Text = "K"
avatarIcon.TextColor3 = Color3.fromRGB(255, 255, 255)
avatarIcon.TextSize = 26
avatarIcon.Font = Enum.Font.GothamBold
avatarIcon.ZIndex = 15
local avCorner = Instance.new("UICorner", avatarIcon)
avCorner.CornerRadius = UDim.new(1, 0)

local creatorName = Instance.new("TextLabel", bannerFrame)
creatorName.Size = UDim2.new(1, -80, 0, 26)
creatorName.Position = UDim2.new(0, 74, 0, 14)
creatorName.BackgroundTransparency = 1
creatorName.Text = "Kauan Xit"
creatorName.TextColor3 = Color3.fromRGB(255, 255, 255)
creatorName.TextSize = 18
creatorName.Font = Enum.Font.GothamBold
creatorName.TextXAlignment = Enum.TextXAlignment.Left
creatorName.ZIndex = 15

local creatorTag = Instance.new("TextLabel", bannerFrame)
creatorTag.Size = UDim2.new(1, -80, 0, 20)
creatorTag.Position = UDim2.new(0, 74, 0, 38)
creatorTag.BackgroundTransparency = 1
creatorTag.Text = "🎮 Roblox: @KauanXit"
creatorTag.TextColor3 = Color3.fromRGB(255, 80, 80)
creatorTag.TextSize = 12
creatorTag.Font = Enum.Font.Gotham
creatorTag.TextXAlignment = Enum.TextXAlignment.Left
creatorTag.ZIndex = 15

local badge = Instance.new("TextLabel", bannerFrame)
badge.Size = UDim2.new(0, 72, 0, 20)
badge.Position = UDim2.new(0, 74, 0, 60)
badge.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
badge.Text = "✦ CRIADOR"
badge.TextColor3 = Color3.fromRGB(255, 255, 255)
badge.TextSize = 10
badge.Font = Enum.Font.GothamBold
badge.ZIndex = 15
local badgeCorner = Instance.new("UICorner", badge)
badgeCorner.CornerRadius = UDim.new(0, 5)

CreateSection(configContent, "Sobre o Script")

local function CreateInfoCard(parent, icon, title, value)
    local card = Instance.new("Frame", parent)
    card.Size = UDim2.new(1, 0, 0, 44)
    card.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
    card.BorderSizePixel = 0
    card.ZIndex = 13
    local cc = Instance.new("UICorner", card) cc.CornerRadius = UDim.new(0, 10)

    local iconL = Instance.new("TextLabel", card)
    iconL.Size = UDim2.new(0, 40, 1, 0)
    iconL.BackgroundTransparency = 1
    iconL.Text = icon
    iconL.TextSize = 20
    iconL.Font = Enum.Font.GothamBold
    iconL.TextColor3 = Color3.fromRGB(255, 80, 80)
    iconL.ZIndex = 14

    local titleLbl = Instance.new("TextLabel", card)
    titleLbl.Size = UDim2.new(1, -48, 0, 18)
    titleLbl.Position = UDim2.new(0, 44, 0, 8)
    titleLbl.BackgroundTransparency = 1
    titleLbl.Text = title
    titleLbl.TextColor3 = Color3.fromRGB(130, 130, 140)
    titleLbl.TextSize = 10
    titleLbl.Font = Enum.Font.Gotham
    titleLbl.TextXAlignment = Enum.TextXAlignment.Left
    titleLbl.ZIndex = 14

    local valueLbl = Instance.new("TextLabel", card)
    valueLbl.Size = UDim2.new(1, -48, 0, 20)
    valueLbl.Position = UDim2.new(0, 44, 0, 24)
    valueLbl.BackgroundTransparency = 1
    valueLbl.Text = value
    valueLbl.TextColor3 = Color3.fromRGB(230, 230, 230)
    valueLbl.TextSize = 13
    valueLbl.Font = Enum.Font.GothamBold
    valueLbl.TextXAlignment = Enum.TextXAlignment.Left
    valueLbl.ZIndex = 14

    return card
end

CreateInfoCard(configContent, "⚡", "SCRIPT", "Kauan Xit v2.0")
CreateInfoCard(configContent, "🎮", "JOGO", "Campo de Armas FFA")
CreateInfoCard(configContent, "⚙", "EXECUTOR", "Delta Executor (Android)")
CreateInfoCard(configContent, "📅", "VERSÃO", "2026  •  Build Estável")
CreateInfoCard(configContent, "🛡", "STATUS", "Funcionando ✅")

CreateSection(configContent, "Atalhos")

local function CreateHotkeyCard(parent, key, desc)
    local card = Instance.new("Frame", parent)
    card.Size = UDim2.new(1, 0, 0, 38)
    card.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
    card.BorderSizePixel = 0
    card.ZIndex = 13
    local cc = Instance.new("UICorner", card) cc.CornerRadius = UDim.new(0, 10)

    local keyBadge = Instance.new("TextLabel", card)
    keyBadge.Size = UDim2.new(0, 90, 0, 26)
    keyBadge.Position = UDim2.new(0, 10, 0.5, -13)
    keyBadge.BackgroundColor3 = Color3.fromRGB(30, 30, 38)
    keyBadge.Text = key
    keyBadge.TextColor3 = Color3.fromRGB(255, 80, 80)
    keyBadge.TextSize = 11
    keyBadge.Font = Enum.Font.GothamBold
    keyBadge.ZIndex = 14
    local kc = Instance.new("UICorner", keyBadge) kc.CornerRadius = UDim.new(0, 6)
    local ks = Instance.new("UIStroke", keyBadge)
    ks.Color = Color3.fromRGB(255, 50, 50) ks.Thickness = 1

    local descLbl = Instance.new("TextLabel", card)
    descLbl.Size = UDim2.new(1, -115, 1, 0)
    descLbl.Position = UDim2.new(0, 110, 0, 0)
    descLbl.BackgroundTransparency = 1
    descLbl.Text = desc
    descLbl.TextColor3 = Color3.fromRGB(190, 190, 190)
    descLbl.TextSize = 11
    descLbl.Font = Enum.Font.Gotham
    descLbl.TextXAlignment = Enum.TextXAlignment.Left
    descLbl.ZIndex = 14

    return card
end

CreateHotkeyCard(configContent, "4 Dedos", "Esconder / Mostrar ícone ⚙")
CreateHotkeyCard(configContent, "RightShift", "Abrir / Fechar menu (PC)")
CreateHotkeyCard(configContent, "Botão ⚙", "Abre o menu principal")
CreateHotkeyCard(configContent, "Header", "Arrastar o menu pela tela")

CreateSection(configContent, "Ações")

local reloadBtn = Instance.new("TextButton", configContent)
reloadBtn.Size = UDim2.new(1, 0, 0, 40)
reloadBtn.BackgroundColor3 = Color3.fromRGB(25, 25, 32)
reloadBtn.BorderSizePixel = 0
reloadBtn.Text = "🔄  Reconectar Patches"
reloadBtn.TextColor3 = Color3.fromRGB(240, 240, 240)
reloadBtn.TextSize = 13
reloadBtn.Font = Enum.Font.GothamBold
reloadBtn.ZIndex = 13
local reloadCorner = Instance.new("UICorner", reloadBtn)
reloadCorner.CornerRadius = UDim.new(0, 10)
local reloadStroke = Instance.new("UIStroke", reloadBtn)
reloadStroke.Color = Color3.fromRGB(60, 60, 75) reloadStroke.Thickness = 1

reloadBtn.MouseButton1Click:Connect(function()
    PatchTools()
    reloadBtn.Text = "✅  Patches Aplicados!"
    reloadBtn.BackgroundColor3 = Color3.fromRGB(20, 60, 30)
    task.delay(2, function()
        reloadBtn.Text = "🔄  Reconectar Patches"
        reloadBtn.BackgroundColor3 = Color3.fromRGB(25, 25, 32)
    end)
end)

local footerLbl = Instance.new("TextLabel", configContent)
footerLbl.Size = UDim2.new(1, 0, 0, 26)
footerLbl.BackgroundTransparency = 1
footerLbl.Text = "— feito com ❤ por Kauan Xit —"
footerLbl.TextColor3 = Color3.fromRGB(80, 80, 90)
footerLbl.TextSize = 11
footerLbl.Font = Enum.Font.Gotham
footerLbl.ZIndex = 13

local funContent = TabContents["✨ Fun"]

CreateSection(funContent, "🔄 Giro do Personagem")
CreateToggle(funContent, "Girar Sem Parar 🌀", "🌀", "Seu personagem gira continuamente no próprio eixo", function(state)
    ToggleSpin(state)
end)
CreateSlider(funContent, "Velocidade do Giro", 1, 20, 5, function(val)
    Config.Spin.Speed = val
end)

CreateSection(funContent, "✨ Visual do Personagem")
CreateToggle(funContent, "Invisível 👻", "👻", "Seu personagem fica completamente invisível", function(state)
    ToggleInvisible(state)
end)
CreateToggle(funContent, "Cabeça Gigante 🗿", "🗿", "Aumenta o tamanho da sua cabeça drasticamente", function(state)
    ToggleBigHead(state)
end)
CreateSlider(funContent, "Tamanho da Cabeça (x)", 2, 8, 3, function(val)
    Config.BigHead.Scale = val
    if Config.BigHead.Enabled then ToggleBigHead(true) end
end)
CreateToggle(funContent, "Personagem Arco-Íris 🌈", "🌈", "Muda a cor do seu personagem em arco-íris contínuo", function(state)
    ToggleRainbowChar(state)
end)
CreateToggle(funContent, "Rastro Neon 💫", "💫", "Rastro colorido neon que aparece ao se mover", function(state)
    ToggleTrailFX(state)
end)
CreateToggle(funContent, "Clone Fantasma 👤", "👤", "Cria um clone semi-transparente azul ao seu lado", function(state)
    ToggleGhostClone(state)
end)

CreateSection(funContent, "🏷 Tag Personalizada")
CreateToggle(funContent, "Tag Neon Flutuante ⚡", "⚡", "Mostra '⚡ KAUAN XIT ⚡' flutuando sobre sua cabeça", function(state)
    ToggleNameTag(state)
end)

CreateSection(funContent, "🌍 Ambiente")
CreateToggle(funContent, "Visão Noturna 🟢", "🟢", "Tinge a tela de verde e ilumina áreas escuras", function(state)
    ToggleNightVision(state)
end)
CreateToggle(funContent, "Modo Discoteca 🕺", "🕺", "A iluminação do mapa pisca em cores aleatórias", function(state)
    ToggleDiscoMode(state)
end)

CreateSection(funContent, "🎯 Outros Jogadores")
CreateToggle(funContent, "Congelar Inimigos 🧊", "🧊", "Todos os inimigos ficam parados sem conseguir mover", function(state)
    ToggleFreezeEnemies(state)
end)

CreateSection(funContent, "📌 Interface")
CreateToggle(funContent, "Modo Segundo Plano 📌", "📌", "Ativa o botão ▼ no menu — minimiza para barra compacta", function(state)
    Config.BackgroundMode.Enabled = state
    MinimizeBtn.Visible = state
    if not state and isMinimized then
        isMinimized = false
        MinimizeBtn.Text = "▼"
        TabBar.Visible = true
        GradientFrame.Visible = true
        TweenService:Create(MainFrame, TweenInfo.new(0.25, Enum.EasingStyle.Back), {
            Size = fullFrameSize,
        }):Play()
        task.delay(0.1, function()
            if activeTab then TabContents[activeTab].Visible = true end
        end)
    end
end)

local dragging = false
local dragInput, dragStart, startPos

Header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = MainFrame.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then dragging = false end
        end)
    end
end)

Header.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement
    or input.UserInputType == Enum.UserInputType.Touch then
        dragInput = input
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        local delta = input.Position - dragStart
        MainFrame.Position = UDim2.new(
            startPos.X.Scale,
            startPos.X.Offset + delta.X,
            startPos.Y.Scale,
            startPos.Y.Offset + delta.Y
        )
    end
end)

local menuOpen = false
local function ToggleMenu()
    menuOpen = not menuOpen
    if menuOpen then
        MainFrame.Visible = true
        MainFrame.Size = UDim2.new(0, 0, 0, 0)
        MainFrame.Position = UDim2.new(0.5, 0, 0.45, 0)
        TweenService:Create(MainFrame, TweenInfo.new(0.25, Enum.EasingStyle.Back), {
            Size = UDim2.new(0, 480, 0, 440),
            Position = UDim2.new(0.5, -240, 0.5, -220),
        }):Play()
    else
        TweenService:Create(MainFrame, TweenInfo.new(0.2, Enum.EasingStyle.Quad), {
            Size = UDim2.new(0, 0, 0, 0),
            Position = UDim2.new(0.5, 0, 0.5, 0),
        }):Play()
        task.delay(0.21, function() MainFrame.Visible = false end)
    end
end

CloseBtn.MouseButton1Click:Connect(function()
    if menuOpen then ToggleMenu() end
end)

local btnDragging  = false
local btnDragStart = nil
local btnStartPos  = nil
local btnMoved     = false

ToggleBtn.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        btnDragging  = true
        btnMoved     = false
        btnDragStart = input.Position
        btnStartPos  = ToggleBtn.Position
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if not btnDragging then return end
    if input.UserInputType ~= Enum.UserInputType.MouseMovement
    and input.UserInputType ~= Enum.UserInputType.Touch then return end

    local delta = input.Position - btnDragStart
    if delta.Magnitude > 8 then btnMoved = true end

    if btnMoved then
        ToggleBtn.Position = UDim2.new(
            0,
            btnStartPos.X.Offset + delta.X,
            0,
            btnStartPos.Y.Offset + delta.Y
        )
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if not btnDragging then return end
    if input.UserInputType ~= Enum.UserInputType.MouseButton1
    and input.UserInputType ~= Enum.UserInputType.Touch then return end

    btnDragging = false

    if not btnMoved then
        ToggleMenu()
    else
        pcall(function()
            local vp = Camera.ViewportSize
            local abs = ToggleBtn.AbsolutePosition
            local sz  = ToggleBtn.AbsoluteSize
            local nx  = math.clamp(abs.X, 4, vp.X - sz.X - 4)
            local ny  = math.clamp(abs.Y, 4, vp.Y - sz.Y - 4)
            TweenService:Create(ToggleBtn, TweenInfo.new(0.12, Enum.EasingStyle.Quad), {
                Position = UDim2.new(0, nx, 0, ny)
            }):Play()
        end)
    end

    btnMoved = false
end)

local iconVisible = true

local function SetIconVisible(state)
    iconVisible = state
    if state then
        ToggleBtn.Visible = true
        TweenService:Create(ToggleBtn, TweenInfo.new(0.25, Enum.EasingStyle.Quad), {
            BackgroundTransparency = 0,
            TextTransparency = 0,
        }):Play()
    else
        TweenService:Create(ToggleBtn, TweenInfo.new(0.25, Enum.EasingStyle.Quad), {
            BackgroundTransparency = 1,
            TextTransparency = 1,
        }):Play()
        task.delay(0.26, function()
            if not iconVisible then
                ToggleBtn.Visible = false
            end
        end)
        if menuOpen then ToggleMenu() end
    end
end

local activeTouches = {}
local fourFingerTriggered = false

UserInputService.InputBegan:Connect(function(input, gpe)
    if input.UserInputType == Enum.UserInputType.Touch then
        activeTouches[input] = true

        local count = 0
        for _ in pairs(activeTouches) do count = count + 1 end

        if count >= 4 and not fourFingerTriggered then
            fourFingerTriggered = true
            SetIconVisible(not iconVisible)
        end
    end

    if not gpe and input.KeyCode == Enum.KeyCode.RightShift then
        if not iconVisible then
            SetIconVisible(true)
        else
            ToggleMenu()
        end
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch then
        activeTouches[input] = nil
        local count = 0
        for _ in pairs(activeTouches) do count = count + 1 end
        if count < 4 then
            fourFingerTriggered = false
        end
    end
end)

LocalPlayer.CharacterAdded:Connect(function(char)
    task.wait(1)
    if Config.Speed.Enabled        then ToggleSpeed(true) end
    if Config.AutoSprint.Enabled   then ToggleAutoSprint(true) end
    if Config.JumpPower.Enabled    then ApplyJumpPower() end
    if Config.InfiniteJump.Enabled then ToggleInfiniteJump(true) end
    if Config.AntiRagdoll.Enabled  then ToggleAntiRagdoll(true) end
    if Config.NoFallDamage.Enabled then ToggleNoFallDamage(true) end
    if Config.Noclip.Enabled       then ToggleNoclip(true) end
    if Config.PlayerSize.Enabled   then task.wait(0.5) ApplyPlayerSize() end
    if Config.Fly.Enabled then
        CleanFly(char)
        ToggleFly(true)
    end
    if Config.InfiniteHealth.Enabled then ToggleInfiniteHealth(true) end
    if Config.Optimization.Shadows    then OPT_Shadows(true)      end
    if Config.Optimization.Particles  then OPT_Particles(true)    end
    if Config.Optimization.Skybox     then OPT_Skybox(true)       end
    if Config.Optimization.LOD        then OPT_LOD(true)          end
    if Config.Optimization.PostFX     then OPT_PostFX(true)       end
    if Config.Optimization.DecalHide  then OPT_DecalHide(true)    end
    if Config.Optimization.AntiAliasOff then OPT_AntiAlias(true)  end
    if Config.Optimization.BrightAmbient then OPT_BrightAmbient(true) end
    if Config.Optimization.FPSCap     then OPT_FPSCap(true, Config.Optimization.FPSCapValue) end
    if Config.ESP.Enabled then
        for _, p in ipairs(Players:GetPlayers()) do
            if p ~= LocalPlayer then CreateESP(p) end
        end
    end
end)

print("✅ KAUAN XIT v3.0 carregado com sucesso! (+22 opções novas)")
print("📌 4 dedos na tela = esconder/mostrar ícone ⚙")
print("📌 RightShift (PC) = mostrar ícone ou abrir menu")
    
-- =========================================================================
-- FIM DO SCRIPT PRINCIPAL
-- =========================================================================

end

-- ==========================================
-- CRONÔMETRO DA KEY (HUD FLUTUANTE)
-- ==========================================
local function CriarCronometroKey(expTime)
    -- Remove cronômetro anterior se existir
    local oldTimer = (pcall(function() return key_CoreGui end) and key_CoreGui or key_Players.LocalPlayer.PlayerGui):FindFirstChild("KX_TimerUI")
    if oldTimer then oldTimer:Destroy() end

    local TimerUI = Instance.new("ScreenGui")
    TimerUI.Name = "KX_TimerUI"
    TimerUI.ResetOnSpawn = false
    TimerUI.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    TimerUI.IgnoreGuiInset = true
    local parentTimer = pcall(function() return key_CoreGui end) and key_CoreGui or key_Players.LocalPlayer:WaitForChild("PlayerGui")
    TimerUI.Parent = parentTimer

    -- Card principal
    local Card = Instance.new("Frame", TimerUI)
    Card.Size = UDim2.new(0, 195, 0, 115)
    Card.Position = UDim2.new(1, -210, 0, 75)
    Card.BackgroundColor3 = Color3.fromRGB(12, 12, 15)
    Card.BorderSizePixel = 0
    Card.Active = true
    Card.ClipsDescendants = false
    local cCorner = Instance.new("UICorner", Card) cCorner.CornerRadius = UDim.new(0, 10)
    local cStroke = Instance.new("UIStroke", Card) cStroke.Color = Color3.fromRGB(255, 50, 50) cStroke.Thickness = 1.5

    -- Barra topo decorativa
    local TopBar = Instance.new("Frame", Card)
    TopBar.Size = UDim2.new(1, 0, 0, 3)
    TopBar.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
    TopBar.BorderSizePixel = 0
    local tbCorner = Instance.new("UICorner", TopBar) tbCorner.CornerRadius = UDim.new(0, 2)

    -- Título
    local TitleLbl = Instance.new("TextLabel", Card)
    TitleLbl.Size = UDim2.new(1, -10, 0, 20)
    TitleLbl.Position = UDim2.new(0, 8, 0, 7)
    TitleLbl.BackgroundTransparency = 1
    TitleLbl.Text = "⏱  KEY ATIVA"
    TitleLbl.TextColor3 = Color3.fromRGB(255, 80, 80)
    TitleLbl.TextSize = 11
    TitleLbl.Font = Enum.Font.GothamBold
    TitleLbl.TextXAlignment = Enum.TextXAlignment.Left

    -- Dias (destaque)
    local DiasLbl = Instance.new("TextLabel", Card)
    DiasLbl.Size = UDim2.new(1, -10, 0, 26)
    DiasLbl.Position = UDim2.new(0, 8, 0, 27)
    DiasLbl.BackgroundTransparency = 1
    DiasLbl.Text = "-- DIAS"
    DiasLbl.TextColor3 = Color3.fromRGB(255, 255, 255)
    DiasLbl.TextSize = 18
    DiasLbl.Font = Enum.Font.GothamBold
    DiasLbl.TextXAlignment = Enum.TextXAlignment.Left

    -- HH:MM:SS
    local TimeLbl = Instance.new("TextLabel", Card)
    TimeLbl.Size = UDim2.new(1, -10, 0, 18)
    TimeLbl.Position = UDim2.new(0, 8, 0, 53)
    TimeLbl.BackgroundTransparency = 1
    TimeLbl.Text = "--:--:--"
    TimeLbl.TextColor3 = Color3.fromRGB(160, 160, 170)
    TimeLbl.TextSize = 13
    TimeLbl.Font = Enum.Font.Gotham
    TimeLbl.TextXAlignment = Enum.TextXAlignment.Left

    -- Botão Sair da Key
    local SairBtn = Instance.new("TextButton", Card)
    SairBtn.Size = UDim2.new(1, -10, 0, 26)
    SairBtn.Position = UDim2.new(0, 5, 1, -31)
    SairBtn.BackgroundColor3 = Color3.fromRGB(160, 20, 20)
    SairBtn.Text = "🚪  Sair da Key"
    SairBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    SairBtn.TextSize = 11
    SairBtn.Font = Enum.Font.GothamBold
    local sCorner = Instance.new("UICorner", SairBtn) sCorner.CornerRadius = UDim.new(0, 6)

    -- Hover effect no botão
    SairBtn.MouseEnter:Connect(function()
        key_TweenService:Create(SairBtn, TweenInfo.new(0.15), {BackgroundColor3 = Color3.fromRGB(220, 30, 30)}):Play()
    end)
    SairBtn.MouseLeave:Connect(function()
        key_TweenService:Create(SairBtn, TweenInfo.new(0.15), {BackgroundColor3 = Color3.fromRGB(160, 20, 20)}):Play()
    end)

    -- Lógica do cronômetro (atualiza a cada segundo)
    local conn
    local RunServiceTimer = game:GetService("RunService")
    local lastSec = -1
    conn = RunServiceTimer.Heartbeat:Connect(function()
        local remaining = expTime - os.time()
        local currentSec = math.floor(remaining)
        if currentSec == lastSec then return end
        lastSec = currentSec

        if remaining <= 0 then
            DiasLbl.Text = "EXPIRADA"
            DiasLbl.TextColor3 = Color3.fromRGB(255, 50, 50)
            TimeLbl.Text = "00:00:00"
            conn:Disconnect()
            return
        end
        local dias  = math.floor(remaining / 86400)
        local horas = math.floor((remaining % 86400) / 3600)
        local mins  = math.floor((remaining % 3600) / 60)
        local segs  = math.floor(remaining % 60)
        DiasLbl.Text = string.format("%d DIA%s", dias, dias == 1 and "" or "S")
        TimeLbl.Text = string.format("%02d:%02d:%02d", horas, mins, segs)
    end)

    -- Ação: Sair da Key — destrói TUDO, nada pode ser reativado sem re-executar
    SairBtn.MouseButton1Click:Connect(function()
        -- 1) Para o cronômetro
        if conn then conn:Disconnect() end

        -- 2) Apaga a key salva no dispositivo
        pcall(function()
            if isfile and isfile("kx_key_salva.txt") then
                delfile("kx_key_salva.txt")
            end
        end)

        -- 3) Destrói TODAS as GUIs do Kauan Xit (CoreGui + PlayerGui)
        local function LimparGuis(parent)
            pcall(function()
                for _, v in ipairs(parent:GetChildren()) do
                    if v:IsA("ScreenGui") and (
                        v.Name:find("KX_") or
                        v.Name:find("Kauan") or
                        v.Name:find("MainGui") or
                        v.Name:find("KauanXit")
                    ) then
                        v:Destroy()
                    end
                end
            end)
        end

        pcall(function() LimparGuis(key_CoreGui) end)
        pcall(function() LimparGuis(key_Players.LocalPlayer.PlayerGui) end)

        -- 4) Destrói o próprio cronômetro por último
        pcall(function() TimerUI:Destroy() end)

        -- Nada reabre — só volta ao executar o script novamente no executor
        print("🔴 KAUAN XIT desativado. Re-execute o script para usar novamente.")
    end)

    -- Arrastar o card (mobile-friendly)
    local UIS2 = game:GetService("UserInputService")
    local dragging2, dragStart2, startPos2 = false, nil, nil
    Card.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
            dragging2 = true
            dragStart2 = input.Position
            startPos2 = Card.Position
        end
    end)
    UIS2.InputChanged:Connect(function(input)
        if dragging2 and (input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart2
            Card.Position = UDim2.new(startPos2.X.Scale, startPos2.X.Offset + delta.X,
                                      startPos2.Y.Scale, startPos2.Y.Offset + delta.Y)
        end
    end)
    UIS2.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
            dragging2 = false
        end
    end)

    -- Animação de entrada
    Card.Position = UDim2.new(1, 10, 0, 75)
    key_TweenService:Create(Card, TweenInfo.new(0.35, Enum.EasingStyle.Back, Enum.EasingDirection.Out),
        {Position = UDim2.new(1, -210, 0, 75)}):Play()
end

-- ==========================================
-- ══════════════════════════════════════════════════════════════
--  GUI DO SISTEMA DE KEY  (versão online)
-- ══════════════════════════════════════════════════════════════
local function CriarSistemaKey()
    -- Checa key salva localmente (evita digitar toda vez)
    local keySalva = LerKeySalva()
    if #keySalva > 0 then
        local valido, msg, expTime = VerificarKeyOnline(keySalva)
        if valido then
            print("🔑 Key salva verificada. Entrando...")
            CarregarScriptPrincipal()
            CriarCronometroKey(expTime)
            return
        end
    end

    -- ── UI ────────────────────────────────────────────────────
    local KeyUI = Instance.new("ScreenGui")
    KeyUI.Name = "KX_KeySystem"
    KeyUI.ResetOnSpawn = false
    KeyUI.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    KeyUI.IgnoreGuiInset = true

    local parentGui = pcall(function() return key_CoreGui end)
        and key_CoreGui or key_Players.LocalPlayer:WaitForChild("PlayerGui")
    KeyUI.Parent = parentGui

    -- Fundo escurecido
    local BlurBg = Instance.new("Frame", KeyUI)
    BlurBg.Size = UDim2.new(1, 0, 1, 0)
    BlurBg.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    BlurBg.BackgroundTransparency = 0.4
    BlurBg.Active = true

    -- Card central
    local MainFrame = Instance.new("Frame", KeyUI)
    MainFrame.Size = UDim2.new(0, 350, 0, 285)
    MainFrame.Position = UDim2.new(0.5, -175, 0.5, -142)
    MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 18)
    MainFrame.BorderSizePixel = 0
    MainFrame.ClipsDescendants = true
    local mCorner = Instance.new("UICorner", MainFrame) mCorner.CornerRadius = UDim.new(0, 10)
    local mStroke = Instance.new("UIStroke", MainFrame) mStroke.Color = Color3.fromRGB(255, 50, 50) mStroke.Thickness = 2

    -- Barra topo
    local TopBar = Instance.new("Frame", MainFrame)
    TopBar.Size = UDim2.new(1, 0, 0, 4)
    TopBar.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
    TopBar.BorderSizePixel = 0

    -- Título
    local Title = Instance.new("TextLabel", MainFrame)
    Title.Size = UDim2.new(1, 0, 0, 40)
    Title.Position = UDim2.new(0, 0, 0, 15)
    Title.BackgroundTransparency = 1
    Title.Text = "⚡ KAUAN XIT ⚡"
    Title.TextColor3 = Color3.fromRGB(255, 255, 255)
    Title.TextSize = 22
    Title.Font = Enum.Font.GothamBold

    local SubTitle = Instance.new("TextLabel", MainFrame)
    SubTitle.Size = UDim2.new(1, 0, 0, 20)
    SubTitle.Position = UDim2.new(0, 0, 0, 45)
    SubTitle.BackgroundTransparency = 1
    SubTitle.Text = "AUTENTICAÇÃO ONLINE"
    SubTitle.TextColor3 = Color3.fromRGB(180, 50, 50)
    SubTitle.TextSize = 12
    SubTitle.Font = Enum.Font.Gotham

    -- Badge "ONLINE"
    local OnlineBadge = Instance.new("TextLabel", MainFrame)
    OnlineBadge.Size = UDim2.new(0, 70, 0, 18)
    OnlineBadge.Position = UDim2.new(1, -80, 0, 12)
    OnlineBadge.BackgroundColor3 = Color3.fromRGB(20, 160, 50)
    OnlineBadge.Text = "● ONLINE"
    OnlineBadge.TextColor3 = Color3.fromRGB(255, 255, 255)
    OnlineBadge.TextSize = 9
    OnlineBadge.Font = Enum.Font.GothamBold
    local obCorner = Instance.new("UICorner", OnlineBadge) obCorner.CornerRadius = UDim.new(1, 0)

    -- Input
    local InputFrame = Instance.new("Frame", MainFrame)
    InputFrame.Size = UDim2.new(0, 300, 0, 45)
    InputFrame.Position = UDim2.new(0.5, -150, 0, 88)
    InputFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
    local iCorner = Instance.new("UICorner", InputFrame) iCorner.CornerRadius = UDim.new(0, 8)
    local iStroke = Instance.new("UIStroke", InputFrame) iStroke.Color = Color3.fromRGB(50, 50, 60)

    local TextBox = Instance.new("TextBox", InputFrame)
    TextBox.Size = UDim2.new(1, -20, 1, 0)
    TextBox.Position = UDim2.new(0, 10, 0, 0)
    TextBox.BackgroundTransparency = 1
    TextBox.Text = ""
    TextBox.PlaceholderText = "Ex: 7B4-8P9-8HP"
    TextBox.TextColor3 = Color3.fromRGB(255, 255, 255)
    TextBox.TextSize = 15
    TextBox.Font = Enum.Font.GothamBold
    TextBox.ClearTextOnFocus = false

    -- Status
    local StatusLbl = Instance.new("TextLabel", MainFrame)
    StatusLbl.Size = UDim2.new(1, -20, 0, 25)
    StatusLbl.Position = UDim2.new(0, 10, 0, 140)
    StatusLbl.BackgroundTransparency = 1
    StatusLbl.Text = "Aguardando sua Key..."
    StatusLbl.TextColor3 = Color3.fromRGB(150, 150, 150)
    StatusLbl.TextSize = 12
    StatusLbl.Font = Enum.Font.Gotham
    StatusLbl.TextWrapped = true

    -- Botão Verificar
    local VerifyBtn = Instance.new("TextButton", MainFrame)
    VerifyBtn.Size = UDim2.new(0, 145, 0, 42)
    VerifyBtn.Position = UDim2.new(0, 25, 0, 185)
    VerifyBtn.BackgroundColor3 = Color3.fromRGB(200, 30, 30)
    VerifyBtn.Text = "Verificar Key"
    VerifyBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    VerifyBtn.TextSize = 14
    VerifyBtn.Font = Enum.Font.GothamBold
    local vCorner = Instance.new("UICorner", VerifyBtn) vCorner.CornerRadius = UDim.new(0, 8)

    -- Botão Pegar Key
    local GetKeyBtn = Instance.new("TextButton", MainFrame)
    GetKeyBtn.Size = UDim2.new(0, 145, 0, 42)
    GetKeyBtn.Position = UDim2.new(0, 180, 0, 185)
    GetKeyBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
    GetKeyBtn.Text = "Pegar Key"
    GetKeyBtn.TextColor3 = Color3.fromRGB(200, 200, 200)
    GetKeyBtn.TextSize = 14
    GetKeyBtn.Font = Enum.Font.GothamBold
    local gCorner = Instance.new("UICorner", GetKeyBtn) gCorner.CornerRadius = UDim.new(0, 8)

    -- ── LÓGICA ───────────────────────────────────────────────
    VerifyBtn.MouseButton1Click:Connect(function()
        local keyFormatada = string.upper(string.gsub(TextBox.Text, "%s+", ""))
        if #keyFormatada == 0 then
            StatusLbl.Text = "⚠ Digite sua Key primeiro!"
            StatusLbl.TextColor3 = Color3.fromRGB(255, 180, 0)
            return
        end

        -- Animação de carregamento
        VerifyBtn.Text = "Verificando..."
        VerifyBtn.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
        StatusLbl.Text = "🔄 Conectando ao servidor..."
        StatusLbl.TextColor3 = Color3.fromRGB(255, 200, 50)
        task.wait(0.1)

        local valido, msg, expTime = VerificarKeyOnline(keyFormatada)

        VerifyBtn.Text = "Verificar Key"
        VerifyBtn.BackgroundColor3 = Color3.fromRGB(200, 30, 30)

        if valido then
            StatusLbl.Text = "✅ " .. msg
            StatusLbl.TextColor3 = Color3.fromRGB(50, 255, 50)

            -- Salva a key para próxima vez
            SalvarKey(keyFormatada)

            task.wait(1)
            KeyUI:Destroy()
            CarregarScriptPrincipal()
            CriarCronometroKey(expTime)
        else
            StatusLbl.Text = "❌ " .. msg
            StatusLbl.TextColor3 = Color3.fromRGB(255, 50, 50)

            -- Shake de erro
            local posOrig = MainFrame.Position
            for i = 1, 3 do
                MainFrame.Position = posOrig + UDim2.new(0, 10, 0, 0)
                task.wait(0.05)
                MainFrame.Position = posOrig - UDim2.new(0, 10, 0, 0)
                task.wait(0.05)
            end
            MainFrame.Position = posOrig
        end
    end)

    GetKeyBtn.MouseButton1Click:Connect(function()
        if setclipboard then
            pcall(function() setclipboard(LINK_DISCORD) end)
            StatusLbl.Text = "🔗 Link copiado! Vá ao Discord."
        else
            StatusLbl.Text = "📱 Acesse o Discord para pegar sua Key!"
        end
        StatusLbl.TextColor3 = Color3.fromRGB(100, 200, 255)
    end)
end

CriarSistemaKey()
