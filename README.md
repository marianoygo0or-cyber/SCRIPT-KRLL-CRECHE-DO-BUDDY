-- KRLL X - V18.33 - COMPLETO (BLOCO 1/6)
-- Criado por YGOR | Ajudante: Vinicius

local P, R, U, T = game:GetService("Players"), game:GetService("RunService"), game:GetService("UserInputService"), game:GetService("TweenService")
local L = game:GetService("Lighting")
local MarketplaceService = game:GetService("MarketplaceService")
local VirtualUser = game:GetService("VirtualUser")
local PathfindingService = game:GetService("PathfindingService")
local PhysicsService = game:GetService("PhysicsService")
local lp = P.LocalPlayer
local pg = lp:WaitForChild("PlayerGui")
local Camera = workspace.CurrentCamera

local Conexoes = {}
local rodando = true

local function Conectar(evento, funcao)
    local conn = evento:Connect(funcao)
    table.insert(Conexoes, conn)
    return conn
end

local function LimparConexoes()
    rodando = false
    for _, conn in ipairs(Conexoes) do
        pcall(function() if conn and conn.Disconnect then conn:Disconnect() end end)
    end
    Conexoes = {}
end

pcall(function()
    if pg:FindFirstChild("KRLLX_UI") then pg:KRLLX_UI:Destroy() end
    local h = gethui and gethui()
    if h and h:FindFirstChild("KRLLX_UI") then h.KRLLX_UI:Destroy() end
end)

local sg = Instance.new("ScreenGui")
sg.Name = "KRLLX_UI"
sg.IgnoreGuiInset = true
sg.ResetOnSpawn = false
sg.DisplayOrder = 100
pcall(function()
    sg.ScreenInsets = Enum.ScreenInsets.None
    sg.ClipToDeviceSafeArea = false
end)
sg.Parent = pg

local function C(c, p, f)
    local o = Instance.new(c)
    for k, v in pairs(p) do o[k] = v end
    o.Parent = f
    return o
end

-- TEMA ROXO NEON
local TC = Color3.fromRGB(140, 75, 255)
local TC_LIGHT = Color3.fromRGB(210, 185, 255)
local TC_GLOW = Color3.fromRGB(175, 95, 255)
local W = Color3.new(1, 1, 1)
local DB = Color3.fromRGB(4, 4, 7)
local WIN_BG = Color3.fromRGB(6, 6, 9)
local WIN_BG_TOP = Color3.fromRGB(11, 9, 18)
local WIN_BG_BOT = Color3.fromRGB(4, 4, 7)
local WIN_TRANS = 0.04
local TAB_BG = Color3.fromRGB(14, 13, 22)
local HOVER_BG = Color3.fromRGB(32, 24, 54)
local BOX_BG = Color3.fromRGB(11, 11, 17)
local ACCENT = Color3.fromRGB(196, 47, 240)
local PURPLE_MAIN = Color3.fromRGB(157, 78, 221)
local PURPLE_BRIGHT = Color3.fromRGB(192, 132, 252)
local SCROLL_COL = Color3.fromRGB(157, 78, 221)
local LINK_BLUE = Color3.fromRGB(88, 160, 255)
local JOIN_GREEN = Color3.fromRGB(82, 224, 112)
local JOIN_HOVER = Color3.fromRGB(110, 240, 140)
local TEXT_MUTED = Color3.fromRGB(152, 156, 174)

local WIN_W, WIN_H = 540, 310
local BAR_W, BAR_H = 380, 16
local BAR_TRANS = 0.12
local HDR_H = 42

local estado = "fechado"
local savedMbPos = UDim2.new(0.5, -BAR_W/2, 0, 42)
local savedMfPos = nil
local mfTween = nil
local animToken = 0

local mapName = game.Name
local gameId = game.PlaceId
if gameId == 0 then gameId = game.GameId end
local pcallSuccess, gameInfo = pcall(function() return MarketplaceService:GetProductInfo(gameId) end)
if pcallSuccess and gameInfo and gameInfo.Name and gameInfo.Name ~= "" then mapName = gameInfo.Name end
if not mapName or mapName == "" or mapName == "Nada" then mapName = nil end

local POKE_ID = "rbxassetid://130448597748330"
local TOP_PANEL_ID = "rbxassetid://114859229892990"
local BOT_PANEL_ID = "rbxassetid://100138237680155"
local INVITE = "https://discord.gg/krllx"

local Lang = "pt"
local L_UI = {
    pt = {
        creditos = "Creditos", principal = "Principal", esp = "ESP", teleporte = "Teleporte", stealth = "Stealth",
        tempo = "INFORMACOES",
        desc = "Esse Script e um hub pra varios mapas e outros que estao em desenvolvimento, meu Script e da minha equipe estamos fazendo varias updait por semana ou quando o mapa da uma updait, bem vindo a KRLL X",
        online = "Jogadores online",
        loading = "Carregando...",
        fov = "FOV", fov_d = "Ajusta o campo de visao (70-120)",
        fullbright = "Fullbright", fullbright_d = "Ilumina o mapa inteiro",
        aviso_buddy = "Aviso Buddy", aviso_buddy_d = "Avisa quando o Bobby chegar perto (40 studs)",
        anti_afk = "Anti-AFK", anti_afk_d = "Evita ser expulso por inatividade",
        vel = "Velocidade", vel_d = "Ajusta a velocidade de movimento",
        pulo = "Pulo", pulo_d = "Ajusta a forca do pulo",
        esp_buddy = "ESP Buddy", esp_buddy_d = "Marca o Bobby (vermelho)",
        esp_players = "ESP Players", esp_players_d = "Marca sobreviventes (verde)",
        esp_hiding = "ESP Esconderijos", esp_hiding_d = "Marca armarios (ciano)",
        esp_lixo = "ESP Lixo", esp_lixo_d = "Marca SO lixos no chao (laranja)",
        tpPorta = "TP Porta Saida", tpPortaDesc = "Teleporta suavemente ate a porta de saida (Cap. 1)",
        atravessarPortas = "Atravessar Portas", atravessarPortasDesc = "Ignora a fisica das portas proximas",
        invisivel = "Invisivel Bobby", invisivelDesc = "Bobby nao te ve (move HRP pro void)",
        ghostPlayer = "Ghost Player", ghostPlayerDesc = "Clone fica parado, voce anda livre"
    },
    en = {
        creditos = "Credits", principal = "Main", esp = "ESP", teleporte = "Teleport", stealth = "Stealth",
        tempo = "INFORMATION",
        desc = "This Script is a hub for multiple maps and others in development, my Script and my team are making several updates per week or when the map updates, welcome to KRLL X",
        online = "Players online",
        loading = "Loading...",
        fov = "FOV", fov_d = "Adjusts field of view (70-120)",
        fullbright = "Fullbright", fullbright_d = "Light up the whole map",
        aviso_buddy = "Buddy Alert", aviso_buddy_d = "Alerts when Bobby gets close (40 studs)",
        anti_afk = "Anti-AFK", anti_afk_d = "Prevents kick for inactivity",
        vel = "Speed", vel_d = "Adjusts movement speed",
        pulo = "Jump", pulo_d = "Adjusts jump power",
        esp_buddy = "ESP Buddy", esp_buddy_d = "Marks Bobby (red)",
        esp_players = "Players ESP", esp_players_d = "Marks survivors (green)",
        esp_hiding = "Hiding Spots ESP", esp_hiding_d = "Marks lockers (cyan)",
        esp_lixo = "Trash ESP", esp_lixo_d = "Marks ONLY floor trash (orange)",
        tpPorta = "TP Exit Door", tpPortaDesc = "Smooth teleport to exit door (Ch. 1)",
        atravessarPortas = "Clip Through Doors", atravessarPortasDesc = "Ignores nearby door physics",
        invisivel = "Invisible to Bobby", invisivelDesc = "Bobby can't see you (HRP to void)",
        ghostPlayer = "Ghost Player", ghostPlayerDesc = "Clone stays, you move freely"
    }
}

local function getT(key) return L_UI[Lang][key] or key end

local frames = 0
local lastTime = os.clock()

local tabIcons = {
    creditos = "rbxassetid://108257502910949",
    principal = "rbxassetid://73672364355291",
    esp = "rbxassetid://109715023501388",
    teleporte = "rbxassetid://112583377525392",
    stealth = "rbxassetid://109756843849644"
}
local tabNames = {"creditos", "principal", "esp", "teleporte", "stealth"}

local function PressScale(btn, alvo)
    local sc = C("UIScale", {Scale=1}, btn)
    Conectar(btn.InputBegan, function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
            T:Create(sc, TweenInfo.new(0.08, Enum.EasingStyle.Sine), {Scale = alvo or 0.96}):Play()
        end
    end)
    Conectar(btn.InputEnded, function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
            T:Create(sc, TweenInfo.new(0.12, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Scale = 1}):Play()
        end
    end)
end

local function AddPurpleStroke(obj, trans, thickness)
    local st = C("UIStroke", {
        Color = PURPLE_MAIN,
        Thickness = thickness or 1,
        Transparency = trans or 0.6,
        ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    }, obj)
    local grad = Instance.new("UIGradient")
    grad.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, PURPLE_BRIGHT),
        ColorSequenceKeypoint.new(0.5, PURPLE_MAIN),
        ColorSequenceKeypoint.new(1, ACCENT)
    })
    grad.Rotation = 45
    grad.Parent = st
    return st
end

-- SPLASH
local ig = C("Frame", {Size=UDim2.fromScale(1,1), BackgroundColor3=Color3.fromRGB(24, 10, 48), BackgroundTransparency=1, ZIndex=10000}, sg)

local function makeEdgeGlow(rot, height, isBottom)
    local f = C("Frame", {
        Size = UDim2.new(1, 0, 0, height),
        Position = isBottom and UDim2.new(0, 0, 1, 0) or UDim2.new(0, 0, 0, 0),
        AnchorPoint = isBottom and Vector2.new(0, 1) or Vector2.new(0, 0),
        BackgroundColor3 = W,
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        ZIndex = 10001
    }, ig)
    local g = Instance.new("UIGradient")
    g.Rotation = rot
    g.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, TC_LIGHT),
        ColorSequenceKeypoint.new(0.45, TC),
        ColorSequenceKeypoint.new(1, TC_GLOW)
    })
    g.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 0),
        NumberSequenceKeypoint.new(0.35, 0.45),
        NumberSequenceKeypoint.new(1, 1)
    })
    g.Parent = f
    local core = C("Frame", {
        Size = UDim2.new(1, 0, 0, 4),
        Position = isBottom and UDim2.new(0, 0, 1, -4) or UDim2.new(0, 0, 0, 0),
        BackgroundColor3 = TC_LIGHT,
        BackgroundTransparency = 0.25,
        BorderSizePixel = 0,
        ZIndex = 10002
    }, f)
    return f, core
end

local auraTop, coreTop = makeEdgeGlow(90, 90, false)
local auraBot, coreBot = makeEdgeGlow(270, 90, true)

local panelSize = UDim2.fromOffset(350, 190)
local topTargetPos = UDim2.new(0.24, 0, 0.28, 0)
local botTargetPos = UDim2.new(0.76, 0, 0.72, 0)

local topPanelImg = C("ImageLabel", {
    Size = panelSize, Position = UDim2.new(0.24, 0, 2.5, 0),
    AnchorPoint = Vector2.new(0.5, 0.5), BackgroundTransparency = 1,
    Image = TOP_PANEL_ID, ScaleType = Enum.ScaleType.Fit, ZIndex = 10001
}, ig)

local botPanelImg = C("ImageLabel", {
    Size = panelSize, Position = UDim2.new(0.76, 0, 2.8, 0),
    AnchorPoint = Vector2.new(0.5, 0.5), BackgroundTransparency = 1,
    Image = BOT_PANEL_ID, ScaleType = Enum.ScaleType.Fit, ZIndex = 10001
}, ig)

local lc = C("Frame", {Size=UDim2.fromOffset(450,170), Position=UDim2.new(0.5, 0, 2.2, 0), AnchorPoint=Vector2.new(0.5,0.5), BackgroundTransparency=1, ZIndex=10002}, ig)
local tvTitle = C("TextLabel", {Size=UDim2.new(1,0,0,105), BackgroundTransparency=1, Text="KRLL X", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=95, TextXAlignment=Enum.TextXAlignment.Center, ZIndex=10003}, lc)

local tvStroke = C("UIStroke", {Color=TC_LIGHT, Thickness=2, Transparency=1}, tvTitle)
local splashShine = Instance.new("UIGradient")
splashShine.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, TC), ColorSequenceKeypoint.new(0.42, TC),
    ColorSequenceKeypoint.new(0.50, W), ColorSequenceKeypoint.new(0.58, TC),
    ColorSequenceKeypoint.new(1, TC)
})
splashShine.Offset = Vector2.new(-1, 0)
splashShine.Parent = tvTitle

C("TextLabel", {Size=UDim2.new(1,0,0,60), Position=UDim2.new(0,0,0,95), BackgroundTransparency=1, Text="V18.33", TextColor3=W, Font=Enum.Font.GothamBold, TextSize=52, TextXAlignment=Enum.TextXAlignment.Center, ZIndex=10003}, lc)
-- BLOCO 2/6 - Botão Flutuante, FPS, Janela e Menu Bar

-- BOTAO FLUTUANTE
local FLOAT_SIZE = 46
local FLOAT_HALF = 23

local pokeFloatBtn = C("ImageButton", {
    Size = UDim2.fromOffset(FLOAT_SIZE, FLOAT_SIZE),
    Position = UDim2.new(0, 12, 0.5, -FLOAT_HALF),
    BackgroundTransparency = 1, Image = POKE_ID,
    ScaleType = Enum.ScaleType.Fit, ImageColor3 = W,
    AutoButtonColor = false, ZIndex = 500, Visible = false
}, sg)

local pokeBtnDrag, pokeBtnStart, pokeBtnOrig, pokeBtnMoved = false, nil, nil, false

Conectar(pokeFloatBtn.InputBegan, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        pokeBtnDrag = true; pokeBtnMoved = false
        pokeBtnStart = i.Position; pokeBtnOrig = pokeFloatBtn.Position
    end
end)

Conectar(U.InputChanged, function(i)
    if pokeBtnDrag and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local delta = i.Position - pokeBtnStart
        if delta.Magnitude > 6 then pokeBtnMoved = true end
        if pokeBtnMoved then
            local cam = workspace.CurrentCamera
            if not cam then return end
            local vps = cam.ViewportSize
            local scaleX, scaleY = pokeBtnOrig.X.Scale, pokeBtnOrig.Y.Scale
            local absX = (vps.X * scaleX) + pokeBtnOrig.X.Offset + delta.X
            local absY = (vps.Y * scaleY) + pokeBtnOrig.Y.Offset + delta.Y
            absX = math.clamp(absX, 0, math.max(0, vps.X - FLOAT_SIZE))
            absY = math.clamp(absY, 0, math.max(0, vps.Y - FLOAT_SIZE))
            pokeFloatBtn.Position = UDim2.new(scaleX, absX - (vps.X * scaleX), scaleY, absY - (vps.Y * scaleY))
        end
    end
end)

Conectar(U.InputEnded, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        if pokeBtnDrag then
            pokeBtnDrag = false
            if not pokeBtnMoved then
                if _G_KrllxTogglePainel then _G_KrllxTogglePainel() end
            end
        end
    end
end)

-- FPS
local fpsBox = C("Frame", {Size=UDim2.fromOffset(118,50), Position=UDim2.new(1,-132,0,10), BackgroundColor3=DB, BackgroundTransparency=0.10, ZIndex=10000}, sg)
C("UICorner", {CornerRadius=UDim.new(0,14)}, fpsBox)
AddPurpleStroke(fpsBox, 0.3, 1.2)
local fpsLabel = C("TextLabel", {Size=UDim2.new(1,-10,1,0), Position=UDim2.fromOffset(10,0), BackgroundTransparency=1, Text="FPS: --\nPLAYERS: --", TextColor3=TC_LIGHT, Font=Enum.Font.GothamBold, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=10001}, fpsBox)

local fpsDrag, fpsStart, fpsOrig = false, nil, nil
Conectar(fpsBox.InputBegan, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        fpsDrag = true; fpsStart = i.Position; fpsOrig = fpsBox.Position
    end
end)
Conectar(U.InputChanged, function(i)
    if fpsDrag and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local delta = i.Position - fpsStart
        local cam = workspace.CurrentCamera
        if not cam then return end
        local vps = cam.ViewportSize
        local scaleX, scaleY = fpsOrig.X.Scale, fpsOrig.Y.Scale
        local absX = (vps.X * scaleX) + fpsOrig.X.Offset + delta.X
        local absY = (vps.Y * scaleY) + fpsOrig.Y.Offset + delta.Y
        local sizeX, sizeY = fpsBox.AbsoluteSize.X, fpsBox.AbsoluteSize.Y
        if vps.X > sizeX then absX = math.clamp(absX, 0, vps.X - sizeX) else absX = 0 end
        if vps.Y > sizeY then absY = math.clamp(absY, 0, vps.Y - sizeY) else absY = 0 end
        fpsBox.Position = UDim2.new(scaleX, absX - (vps.X * scaleX), scaleY, absY - (vps.Y * scaleY))
    end
end)
Conectar(U.InputEnded, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then fpsDrag = false end
end)

Conectar(R.RenderStepped, function()
    if not rodando then return end
    frames = frames + 1
    if os.clock() - lastTime >= 1 then
        fpsLabel.Text = "FPS: "..frames.."\nPLAYERS: "..#P:GetPlayers()
        frames = 0; lastTime = os.clock()
    end
end)

-- JANELA PRINCIPAL
local mf = C("Frame", {
    Size=UDim2.fromOffset(WIN_W,WIN_H),
    Position=UDim2.new(.5,-WIN_W/2,.5,-WIN_H/2),
    BackgroundColor3=WIN_BG,
    BackgroundTransparency=WIN_TRANS,
    Visible=false,
    ClipsDescendants=true,
    ZIndex=10
}, sg)
local mfCorner = C("UICorner", {CornerRadius=UDim.new(0,18)}, mf)
local mfGrad = Instance.new("UIGradient")
mfGrad.Rotation = 90
mfGrad.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, WIN_BG_TOP),
    ColorSequenceKeypoint.new(0.45, WIN_BG),
    ColorSequenceKeypoint.new(1, WIN_BG_BOT)
})
mfGrad.Parent = mf
local mfScale = C("UIScale", {Scale=1}, mf)

local tb = C("Frame", {Size=UDim2.new(1,0,0,HDR_H), BackgroundTransparency=1, ClipsDescendants=true, ZIndex=11}, mf)

local barShine = C("Frame", {
    Size = UDim2.new(0, 95, 1, 0),
    Position = UDim2.new(-1, 0, 0, 0),
    BackgroundColor3 = TC_LIGHT,
    BackgroundTransparency = 0.35,
    BorderSizePixel = 0,
    Visible = false,
    ZIndex = 12
}, tb)
local barShineGrad = Instance.new("UIGradient")
barShineGrad.Transparency = NumberSequence.new({
    NumberSequenceKeypoint.new(0, 1),
    NumberSequenceKeypoint.new(0.5, 0),
    NumberSequenceKeypoint.new(1, 1)
})
barShineGrad.Parent = barShine

task.spawn(function()
    while rodando and barShine and barShine.Parent do
        barShine.Position = UDim2.new(-0.5, 0, 0, 0)
        local tw = T:Create(barShine, TweenInfo.new(1.6, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {
            Position = UDim2.new(1.2, 0, 0, 0)
        })
        tw:Play(); tw.Completed:Wait(); task.wait(0.5)
    end
end)

local hdLine = C("Frame", {
    Size = UDim2.new(1, -28, 0, 2),
    Position = UDim2.new(0, 14, 1, -2),
    BackgroundColor3 = PURPLE_MAIN,
    BorderSizePixel = 0,
    ZIndex = 11
}, tb)
local hdLineGrad = Instance.new("UIGradient")
hdLineGrad.Transparency = NumberSequence.new({
    NumberSequenceKeypoint.new(0, 1),
    NumberSequenceKeypoint.new(0.25, 0.25),
    NumberSequenceKeypoint.new(0.5, 0.05),
    NumberSequenceKeypoint.new(0.75, 0.25),
    NumberSequenceKeypoint.new(1, 1)
})
hdLineGrad.Parent = hdLine

local hdLogo = C("ImageLabel", {
    Size = UDim2.fromOffset(26, 26),
    Position = UDim2.fromOffset(14, 8),
    BackgroundTransparency = 1,
    Image = POKE_ID,
    ScaleType = Enum.ScaleType.Fit,
    ImageColor3 = W,
    ZIndex = 13
}, tb)

local hdTitle = C("TextLabel", {
    Size = UDim2.fromOffset(100, 22),
    Position = UDim2.fromOffset(46, 10),
    BackgroundTransparency = 1,
    Text = "KRLL X",
    TextColor3 = W,
    Font = Enum.Font.GothamBlack,
    TextSize = 16,
    TextXAlignment = Enum.TextXAlignment.Left,
    TextYAlignment = Enum.TextYAlignment.Center,
    ZIndex = 13
}, tb)

local hdTitleGrad = Instance.new("UIGradient")
hdTitleGrad.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, TC),
    ColorSequenceKeypoint.new(0.40, TC),
    ColorSequenceKeypoint.new(0.50, W),
    ColorSequenceKeypoint.new(0.60, TC),
    ColorSequenceKeypoint.new(1, TC)
})
hdTitleGrad.Offset = Vector2.new(-1, 0)
hdTitleGrad.Parent = hdTitle

task.spawn(function()
    while rodando and hdTitle and hdTitle.Parent do
        hdTitleGrad.Offset = Vector2.new(-1, 0)
        local tw = T:Create(hdTitleGrad, TweenInfo.new(1.5, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {
            Offset = Vector2.new(1, 0)
        })
        tw:Play(); tw.Completed:Wait(); task.wait(0.35)
    end
end)

local subText = mapName and (mapName .. " | By KRLL X") or "By KRLL X"
local hdSub = C("TextLabel", {
    Size = UDim2.fromOffset(250, 16),
    Position = UDim2.fromOffset(134, 14),
    BackgroundTransparency = 1,
    Text = subText,
    TextColor3 = TEXT_MUTED,
    Font = Enum.Font.GothamMedium,
    TextSize = 11,
    TextXAlignment = Enum.TextXAlignment.Left,
    TextTruncate = Enum.TextTruncate.AtEnd,
    ZIndex = 13
}, tb)

local barVer = C("TextLabel", {
    Size = UDim2.fromOffset(60, BAR_H),
    Position = UDim2.fromOffset(18, 0),
    BackgroundTransparency = 1,
    Text = "V18.33",
    TextColor3 = W,
    Font = Enum.Font.GothamBold,
    TextSize = 10,
    TextXAlignment = Enum.TextXAlignment.Left,
    TextYAlignment = Enum.TextYAlignment.Center,
    Visible = false,
    ZIndex = 14
}, tb)

local barName = C("TextLabel", {
    Size = UDim2.fromScale(1, 1),
    Position = UDim2.fromOffset(0, 0),
    BackgroundTransparency = 1,
    Text = "K R L L X",
    TextColor3 = W,
    Font = Enum.Font.GothamBlack,
    TextSize = 12,
    TextXAlignment = Enum.TextXAlignment.Center,
    TextYAlignment = Enum.TextYAlignment.Center,
    Visible = false,
    ZIndex = 14
}, tb)

local barNameGrad = Instance.new("UIGradient")
barNameGrad.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, TC),
    ColorSequenceKeypoint.new(0.40, TC),
    ColorSequenceKeypoint.new(0.50, W),
    ColorSequenceKeypoint.new(0.60, TC),
    ColorSequenceKeypoint.new(1, TC)
})
barNameGrad.Offset = Vector2.new(-1, 0)
barNameGrad.Parent = barName

task.spawn(function()
    while rodando and barName and barName.Parent do
        barNameGrad.Offset = Vector2.new(-1, 0)
        local tw = T:Create(barNameGrad, TweenInfo.new(1.5, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {
            Offset = Vector2.new(1, 0)
        })
        tw:Play(); tw.Completed:Wait(); task.wait(0.35)
    end
end)

local mp = C("TextButton", {
    Size = UDim2.fromOffset(40, BAR_H),
    Position = UDim2.new(1, -44, 0, 0),
    BackgroundTransparency = 1,
    Text = "≡",
    TextColor3 = TC,
    Font = Enum.Font.GothamBold,
    TextSize = 17,
    TextXAlignment = Enum.TextXAlignment.Center,
    TextYAlignment = Enum.TextYAlignment.Center,
    Visible = false,
    ZIndex = 15
}, tb)

Conectar(mp.MouseEnter, function() T:Create(mp, TweenInfo.new(0.12), {TextColor3 = TC_LIGHT}):Play() end)
Conectar(mp.MouseLeave, function() T:Create(mp, TweenInfo.new(0.12), {TextColor3 = TC}):Play() end)

local mBtn = C("TextButton", {Size=UDim2.fromOffset(36,36), Position=UDim2.new(1,-80,0,3), BackgroundColor3=PURPLE_MAIN, BackgroundTransparency=1, Text="-", TextColor3=W, Font=Enum.Font.GothamBold, TextSize=23, TextXAlignment=Enum.TextXAlignment.Center, TextYAlignment=Enum.TextYAlignment.Center, ZIndex=12}, tb)
C("UICorner", {CornerRadius=UDim.new(0,10)}, mBtn)
local cBtn = C("TextButton", {Size=UDim2.fromOffset(36,36), Position=UDim2.new(1,-42,0,3), BackgroundColor3=Color3.fromRGB(235,85,90), BackgroundTransparency=1, Text="X", TextColor3=W, Font=Enum.Font.GothamBold, TextSize=16, TextXAlignment=Enum.TextXAlignment.Center, TextYAlignment=Enum.TextYAlignment.Center, ZIndex=12}, tb)
C("UICorner", {CornerRadius=UDim.new(0,10)}, cBtn)

Conectar(mBtn.MouseEnter, function() T:Create(mBtn, TweenInfo.new(0.12), {BackgroundTransparency=0.45}):Play() end)
Conectar(mBtn.MouseLeave, function() T:Create(mBtn, TweenInfo.new(0.12), {BackgroundTransparency=1}):Play() end)
Conectar(cBtn.MouseEnter, function() T:Create(cBtn, TweenInfo.new(0.12), {BackgroundTransparency=0.35}):Play() end)
Conectar(cBtn.MouseLeave, function() T:Create(cBtn, TweenInfo.new(0.12), {BackgroundTransparency=1}):Play() end)
-- BLOCO 3/6 - Arrastar, Menu Lateral, Abas e Helpers UI

-- ARRASTAR
local dr, ds2, dp, drMoved = false, nil, nil, false
Conectar(tb.InputBegan, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        local pos = i.Position
        if estado == "minimizado" then
            local p0 = mp.AbsolutePosition
            local ps = mp.AbsoluteSize
            if pos.X >= p0.X and pos.X <= p0.X + ps.X and pos.Y >= p0.Y and pos.Y <= p0.Y + ps.Y then return end
        else
            if pos.X > cBtn.AbsolutePosition.X - 4 then return end
        end
        dr = true
        drMoved = false
        ds2 = i.Position
        dp = Vector2.new(mf.AbsolutePosition.X, mf.AbsolutePosition.Y)
        if mfTween then
            mfTween:Cancel()
            mfTween = nil
        end
    end
end)

Conectar(U.InputChanged, function(i)
    if dr and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local delta = i.Position - ds2
        if delta.Magnitude > 6 then drMoved = true end
        if drMoved then
            local cam = workspace.CurrentCamera
            if not cam then return end
            local vps = cam.ViewportSize
            local newX = dp.X + delta.X
            local newY = dp.Y + delta.Y
            local w, h = mf.AbsoluteSize.X, mf.AbsoluteSize.Y
            newX = math.clamp(newX, 0, math.max(0, vps.X - w))
            newY = math.clamp(newY, 0, math.max(0, vps.Y - h))
            mf.Position = UDim2.fromOffset(newX, newY)
            if estado == "minimizado" then savedMbPos = mf.Position else savedMfPos = mf.Position end
        end
    end
end)

Conectar(U.InputEnded, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        if dr then
            dr = false
            if estado == "minimizado" and not drMoved then
                if _G_AbrirDaBarrinha then _G_AbrirDaBarrinha() end
            end
        end
    end
end)

-- MENU LATERAL
local SB_W = 158
local sb = C("Frame", {Size=UDim2.new(0, SB_W, 1, -(HDR_H + 12)), Position=UDim2.fromOffset(10, HDR_H + 6), BackgroundTransparency=1, ClipsDescendants=true, ZIndex=11}, mf)

local divisorGlow = C("Frame", {
    Size = UDim2.new(0, 7, 1, -(HDR_H + 24)),
    Position = UDim2.fromOffset(10 + SB_W + 2, HDR_H + 8),
    BackgroundColor3 = PURPLE_MAIN,
    BackgroundTransparency = 0.8,
    BorderSizePixel = 0,
    ZIndex = 13
}, mf)
C("UICorner", {CornerRadius = UDim.new(1, 0)}, divisorGlow)

local divisorRoxo = C("Frame", {
    Size = UDim2.new(0, 3, 1, -(HDR_H + 24)),
    Position = UDim2.fromOffset(10 + SB_W + 4, HDR_H + 8),
    BackgroundColor3 = ACCENT,
    BorderSizePixel = 0,
    ZIndex = 14
}, mf)
C("UICorner", {CornerRadius = UDim.new(1, 0)}, divisorRoxo)

local divGrad = Instance.new("UIGradient")
divGrad.Rotation = 90
divGrad.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, PURPLE_BRIGHT),
    ColorSequenceKeypoint.new(0.5, PURPLE_MAIN),
    ColorSequenceKeypoint.new(1, ACCENT)
})
divGrad.Parent = divisorRoxo

local CA_X = 178
local ca = C("Frame", {Size=UDim2.new(1, -(CA_X + 10), 1, -(HDR_H + 12)), Position=UDim2.fromOffset(CA_X, HDR_H + 6), BackgroundTransparency=1, ClipsDescendants=true, ZIndex=11}, mf)

-- ABAS
local tabs = {}
local tabIconObjs = {}
local tabTextObjs = {}
local abaAtual = 1

local function rowY(i) return 6 + (i - 1) * 44 end

for i, key in ipairs(tabNames) do
    local btn = C("TextButton", {
        Size=UDim2.new(1,0,0,38),
        Position=UDim2.fromOffset(0, rowY(i)),
        BackgroundColor3=TAB_BG,
        BackgroundTransparency=0,
        Text="",
        ZIndex=13
    }, sb)
    C("UICorner", {CornerRadius=UDim.new(0,12)}, btn)

    if tabIcons[key] then
        pcall(function()
            tabIconObjs[i] = C("ImageLabel", {Size=UDim2.fromOffset(20,20), Position=UDim2.fromOffset(12,9), BackgroundTransparency=1, Image=tabIcons[key], ImageColor3=W, ScaleType=Enum.ScaleType.Fit, ZIndex=14}, btn)
        end)
    end

    local txt = C("TextLabel", {Size=UDim2.new(1,-46,1,0), Position=UDim2.fromOffset(40,0), BackgroundTransparency=1, Text=getT(key), TextColor3=W, Font=Enum.Font.GothamMedium, TextSize=13, TextXAlignment=Enum.TextXAlignment.Left, TextYAlignment=Enum.TextYAlignment.Center, ZIndex=14}, btn)
    tabTextObjs[i] = txt

    Conectar(btn.MouseEnter, function() T:Create(btn, TweenInfo.new(0.12, Enum.EasingStyle.Sine), {BackgroundColor3 = HOVER_BG}):Play() end)
    Conectar(btn.MouseLeave, function() T:Create(btn, TweenInfo.new(0.12, Enum.EasingStyle.Sine), {BackgroundColor3 = TAB_BG}):Play() end)
    PressScale(btn, 0.96)

    tabs[i] = btn
end

local hlSlide = C("Frame", {Size=UDim2.new(0,4,0,26), Position=UDim2.fromOffset(0, rowY(1) + 6), BackgroundColor3=ACCENT, BorderSizePixel=0, ZIndex=15}, sb)
C("UICorner", {CornerRadius=UDim.new(0,2)}, hlSlide)
local hlGrad = Instance.new("UIGradient")
hlGrad.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, PURPLE_BRIGHT),
    ColorSequenceKeypoint.new(1, ACCENT)
})
hlGrad.Rotation = 90
hlGrad.Parent = hlSlide

local pages = {}
for i = 1, #tabNames do
    pages[i] = C("Frame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, Visible=(i==1), ZIndex=12}, ca)
end

local function ChangeTab(index, semAnimacao)
    abaAtual = index
    for i, btn in ipairs(tabs) do
        local active = (i == index)
        T:Create(btn, TweenInfo.new(0.18, Enum.EasingStyle.Sine), {BackgroundColor3 = TAB_BG}):Play()
        if tabTextObjs[i] then
            tabTextObjs[i].Font = active and Enum.Font.GothamBold or Enum.Font.GothamMedium
            tabTextObjs[i].TextColor3 = W
        end
        if tabIconObjs[i] then tabIconObjs[i].ImageColor3 = W end
        pages[i].Visible = active
    end
    T:Create(hlSlide, TweenInfo.new(0.28, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = UDim2.fromOffset(0, rowY(index) + 6)}):Play()
    local pgv = pages[index]
    if pgv and not semAnimacao then
        pgv.Position = UDim2.fromOffset(0, 10)
        T:Create(pgv, TweenInfo.new(0.22, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position = UDim2.fromOffset(0, 0)}):Play()
    end
end

for i, btn in ipairs(tabs) do
    Conectar(btn.MouseButton1Click, function() ChangeTab(i) end)
end

-- HELPERS UI
local aS = nil
Conectar(U.InputChanged, function(i)
    if aS and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local sx = math.clamp((i.Position.X - aS.b.AbsolutePosition.X) / aS.b.AbsoluteSize.X, 0, 1)
        aS.f.Size = UDim2.new(sx, 0, 1, 0)
        local v = math.floor(aS.m + (aS.x - aS.m) * sx)
        aS.l.Text = aS.t..": "..v
        aS.c(v)
    end
end)
Conectar(U.InputEnded, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then aS = nil end
end)

local function Ctg(p, tKey, dKey, y, cb, defOn)
    local f = C("Frame", {Size=UDim2.new(1,-16,0,54), Position=UDim2.fromOffset(8,y), BackgroundTransparency=1, ZIndex=12}, p)
    C("TextLabel", {Size = UDim2.new(1,-68,0,19), Position = UDim2.fromOffset(0,3), BackgroundTransparency = 1, Text = getT(tKey), TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 13, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 12}, f)
    C("TextLabel", {Size = UDim2.new(1,-68,0,22), Position = UDim2.fromOffset(0,23), BackgroundTransparency = 1, Text = getT(dKey), TextColor3 = TEXT_MUTED, Font = Enum.Font.GothamMedium, TextSize = 10, TextWrapped = true, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 12}, f)
    local s = C("TextButton", {Size=UDim2.fromOffset(44,22), Position=UDim2.new(1,-48,0.5,-11), BackgroundColor3=Color3.fromRGB(36,38,52), Text="", ZIndex=13}, f)
    C("UICorner", {CornerRadius=UDim.new(1,0)}, s)
    local c = C("Frame", {Size=UDim2.fromOffset(18,18), Position=UDim2.new(0,2,0.5,-9), BackgroundColor3=W, ZIndex=14}, s)
    C("UICorner", {CornerRadius=UDim.new(1,0)}, c)
    local o = defOn or false
    if o then s.BackgroundColor3 = ACCENT; c.Position = UDim2.new(1,-20,0.5,-9) end
    cb(o)
    Conectar(s.MouseButton1Click, function()
        o = not o
        T:Create(s, TweenInfo.new(.2, Enum.EasingStyle.Sine), {BackgroundColor3 = o and ACCENT or Color3.fromRGB(36,38,52)}):Play()
        T:Create(c, TweenInfo.new(.2, Enum.EasingStyle.Sine), {Position = o and UDim2.new(1,-20,0.5,-9) or UDim2.new(0,2,0.5,-9)}):Play()
        cb(o)
    end)
end

local function Csl(p, tKey, y, mn, mx, df, cb)
    local f = C("Frame", {Size=UDim2.new(1,-16,0,56), Position=UDim2.fromOffset(8,y), BackgroundTransparency=1, ZIndex=12}, p)
    local l = C("TextLabel", {Size=UDim2.new(1,0,0,18), BackgroundTransparency=1, Text=getT(tKey)..": "..df, TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=12}, f)
    local b = C("Frame", {Size=UDim2.new(1,0,0,12), Position=UDim2.fromOffset(0,28), BackgroundColor3=Color3.fromRGB(36,38,52), ZIndex=13}, f)
    C("UICorner", {CornerRadius=UDim.new(1,0)}, b)
    local fl = C("Frame", {Size=UDim2.new((df-mn)/(mx-mn),0,1,0), BackgroundColor3=ACCENT, ZIndex=14}, b)
    C("UICorner", {CornerRadius=UDim.new(1,0)}, fl)
    Conectar(b.InputBegan, function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
            aS = {b=b, f=fl, l=l, m=mn, x=mx, t=getT(tKey), c=cb, key=tKey}
            local sx = math.clamp((i.Position.X - b.AbsolutePosition.X) / b.AbsoluteSize.X, 0, 1)
            fl.Size = UDim2.new(sx, 0, 1, 0)
            local v = math.floor(mn + (mx - mn) * sx)
            l.Text = getT(tKey)..": "..v
            cb(v)
        end
    end)
end
-- BLOCO 4/6 - Funcionalidades Básicas + ESP

-- FOV
local fovAtual = 70
Conectar(R.RenderStepped, function()
    if not rodando then return end
    local cam = workspace.CurrentCamera
    if cam and cam.FieldOfView ~= fovAtual then
        cam.FieldOfView = fovAtual
    end
end)

-- FULLBRIGHT
local savedLighting = nil
local savedEffects = {}
local savedAtmosphere = nil
local savedSky = nil
local function fullbrightOn()
    if not savedLighting then
        savedLighting = {Brightness = L.Brightness, Ambient = L.Ambient, OutdoorAmbient = L.OutdoorAmbient, ClockTime = L.ClockTime, FogStart = L.FogStart, FogEnd = L.FogEnd, FogColor = L.FogColor, GlobalShadows = L.GlobalShadows, EnvironmentDiffuseScale = L.EnvironmentDiffuseScale, EnvironmentSpecularScale = L.EnvironmentSpecularScale}
    end
    L.Brightness = 2; L.Ambient = Color3.new(1,1,1); L.OutdoorAmbient = Color3.new(1,1,1)
    L.ClockTime = 14; L.FogStart = 100000; L.FogEnd = 1000000; L.FogColor = Color3.new(1,1,1)
    L.GlobalShadows = false; L.EnvironmentDiffuseScale = 1; L.EnvironmentSpecularScale = 1
    for _, e in ipairs(L:GetChildren()) do
        if e:IsA("Atmosphere") then
            if not savedAtmosphere then savedAtmosphere = e:Clone() end
            e:Destroy()
        elseif e:IsA("Sky") then
            if not savedSky then savedSky = e:Clone() end
            e:Destroy()
        elseif e:IsA("PostEffect") then
            savedEffects[e] = e.Enabled
            e.Enabled = false
        end
    end
end
local function fullbrightOff()
    if savedLighting then
        L.Brightness = savedLighting.Brightness; L.Ambient = savedLighting.Ambient
        L.OutdoorAmbient = savedLighting.OutdoorAmbient; L.ClockTime = savedLighting.ClockTime
        L.FogStart = savedLighting.FogStart; L.FogEnd = savedLighting.FogEnd
        L.FogColor = savedLighting.FogColor; L.GlobalShadows = savedLighting.GlobalShadows
        L.EnvironmentDiffuseScale = savedLighting.EnvironmentDiffuseScale
        L.EnvironmentSpecularScale = savedLighting.EnvironmentSpecularScale
        savedLighting = nil
    end
    if savedAtmosphere and not L:FindFirstChildOfClass("Atmosphere") then savedAtmosphere:Clone().Parent = L end
    if savedSky and not L:FindFirstChildOfClass("Sky") then savedSky:Clone().Parent = L end
    for e, en in pairs(savedEffects) do if e and e.Parent then e.Enabled = en end end
    savedEffects = {}
end

-- ANTI-AFK
local antiAfkOn = false
local afkTimer = 0
Conectar(R.Heartbeat, function(dt)
    if not rodando then return end
    if antiAfkOn then
        afkTimer = afkTimer + dt
        if afkTimer >= 10 then
            afkTimer = 0
            if VirtualUser then
                VirtualUser:CaptureController()
                VirtualUser:ClickButton2(Vector2.new(0, 0))
            end
            if U.MouseClick then
                U:MouseClick(Enum.UserInputType.MouseButton1, Vector2.new(100, 100), false)
            end
        end
    else
        afkTimer = 0
    end
end)

-- VELOCIDADE
local velocidadeAtual = 16
Conectar(R.Heartbeat, function()
    if not rodando then return end
    local char = lp.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum or hum.Health <= 0 then return end
    if hum.WalkSpeed ~= velocidadeAtual then
        hum.WalkSpeed = velocidadeAtual
    end
end)

-- PULO
local puloAtual = 50
local function applyJump()
    local char = lp.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then
            hum.UseJumpPower = true
            hum.JumpPower = puloAtual
        end
    end
end
applyJump()
Conectar(lp.CharacterAdded, function()
    task.wait(0.5)
    applyJump()
end)

-- ESP
local espBuddyOn = false
local espPlayersOn = false
local espHidingOn = false
local espTrashOn = false
local avisoBuddyOn = false
local espObjects = {}
local bobbyDistance = 999

local BLACKLIST = {"coreviewmodel", "seat", "carried", "flashlight", "bomb", "fuseshake", "fusheshake", "viewmodel", "arrivingvan", "cutscenevan"}
local FURNITURE_BLACKLIST = {"chair","cadeira","table","mesa","stool","banco","seat","bench","desk","armario","locker","cabinet","van","car","truck","bus","door","porta","gate","portao","vent","shelf","prateleira","box","caixa","crate","bucket","balde","plant","planta","flower","flor","pot","vaso","lamp","lampada","light","luz","tv","computer","computador","phone","telefone","radio","radio_","toy","brinquedo","balloon","billy","button","key","battery","baterias","first","aid","kit","turkey","salt","milk","fixture","block","rock","pedra","tree","arvore","pumpkin","abobora","corn","milho","basket","cesta","jar","vidro","glass","cup","caneca"}
local TRASH_KEYWORDS = {"trash","lixo","litter","garbage","junk","debris","wrapper","embalagem","paper","papel","piece","bit","scrap","rubbish","pickup_trash","trashpile","trash_pile","pile","bag","saco","bottle","garrafa","can_","lata","napkin","guardanapo","stain","mancha","spill","sujeira","dirt","sujidade","crumple","amassado"}

local function getRoot(m)
    if not m then return nil end
    if m:IsA("Model") then
        if m.PrimaryPart then return m.PrimaryPart end
        local hrp = m:FindFirstChild("HumanoidRootPart")
        if hrp then return hrp end
        for _, d in ipairs(m:GetDescendants()) do
            if d:IsA("BasePart") then return d end
        end
    elseif m:IsA("BasePart") then
        return m
    end
    return nil
end

local function isPlayerChar(m)
    for _, pl in ipairs(P:GetPlayers()) do
        if pl.Character == m then return true end
    end
    return false
end

local function isBobby(m)
    if not m or not m:IsA("Model") or not m:FindFirstChildOfClass("Humanoid") or isPlayerChar(m) then return false end
    if string.lower(m.Name) ~= "monster" then return false end
    local f = workspace:FindFirstChild("ChapterRuntime")
    return f and m:IsDescendantOf(f)
end

local function isNPC(m)
    if not m or not m:IsA("Model") or not m:FindFirstChildOfClass("Humanoid") or isPlayerChar(m) then return false end
    local n = string.lower(m.Name)
    local p = string.lower(m:GetFullName())
    for _, b in ipairs(BLACKLIST) do
        if p:find(b) then return false end
    end
    return n == "npc_girl" or n == "npc_janitor" or (n == "rig" and p:find("mini_billy"))
end

local function isTrash(o)
    if not o or not (o:IsA("Model") or o:IsA("BasePart")) then return false end
    local pr = o:FindFirstChildOfClass("ProximityPrompt")
    if not pr then return false end
    local at = string.lower(pr.ActionText or "")
    if at ~= "pegar" and at ~= "pick" and at ~= "pick up" and at ~= "pegue" then return false end
    local n = string.lower(o.Name)
    local p = string.lower(o:GetFullName())
    local ot = string.lower(pr.ObjectText or "")
    for _, b in ipairs(FURNITURE_BLACKLIST) do
        if n:find(b) or p:find(b) or ot:find(b) then return false end
    end
    for _, g in ipairs(TRASH_KEYWORDS) do
        if n:find(g) or p:find(g) then return true end
    end
    return false
end

local function removeEspFor(m)
    local o = espObjects[m]
    if o then
        if o.hl and o.hl.Parent then o.hl:Destroy() end
        if o.bb and o.bb.Parent then o.bb:Destroy() end
        espObjects[m] = nil
    end
end

local function makeEspObject(m, root, col, nm, kind, ib)
    if espObjects[m] then return end
    local hl = Instance.new("Highlight")
    hl.FillColor = col; hl.OutlineColor = col
    hl.FillTransparency = ib and 0.2 or 0.5
    hl.OutlineTransparency = 0
    hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
    hl.Parent = m
    local bb = Instance.new("BillboardGui")
    bb.Size = UDim2.new(0, ib and 280 or 220, 0, ib and 50 or 40)
    bb.StudsOffset = Vector3.new(0, ib and 4 or 3, 0)
    bb.AlwaysOnTop = true; bb.Adornee = root; bb.Parent = m
    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, 0, 1, 0); lbl.BackgroundTransparency = 1
    lbl.Text = nm; lbl.Font = Enum.Font.GothamBlack
    lbl.TextSize = ib and 18 or 14; lbl.TextColor3 = col
    lbl.TextStrokeColor3 = Color3.new(0, 0, 0); lbl.TextStrokeTransparency = 0
    lbl.TextWrapped = true; lbl.Parent = bb
    espObjects[m] = {hl=hl, bb=bb, lbl=lbl, root=root, kind=kind, name=nm, isBobby=ib}
end

-- AVISO BUDDY
local avisoFrame = Instance.new("Frame")
avisoFrame.Size = UDim2.fromOffset(180, 32)
avisoFrame.Position = UDim2.new(0.5, -90, 0, 8)
avisoFrame.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
avisoFrame.BackgroundTransparency = 1
avisoFrame.Visible = false; avisoFrame.ZIndex = 50; avisoFrame.Parent = sg
Instance.new("UICorner", avisoFrame).CornerRadius = UDim.new(0, 8)
Instance.new("UIStroke", avisoFrame).Color = Color3.fromRGB(255, 50, 50)
Instance.new("UIStroke", avisoFrame).Thickness = 1

local avisoLabel = Instance.new("TextLabel")
avisoLabel.Size = UDim2.new(1, -10, 1, 0)
avisoLabel.BackgroundTransparency = 1
avisoLabel.Text = "BOBBY PERTO!"
avisoLabel.Font = Enum.Font.GothamBold; avisoLabel.TextSize = 14
avisoLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
avisoLabel.Parent = avisoFrame

local avisoCD = false
local function mostrarAviso()
    if avisoCD then return end
    avisoCD = true
    avisoFrame.Visible = true
    avisoFrame.BackgroundTransparency = 0.15
    task.wait(2)
    avisoFrame.BackgroundTransparency = 1
    task.wait(0.5)
    avisoFrame.Visible = false
    task.delay(6, function() avisoCD = false end)
end

-- SCAN ESP
task.spawn(function()
    while rodando and sg and sg.Parent do
        task.wait(1)
        if espBuddyOn or espPlayersOn or espHidingOn or espTrashOn or avisoBuddyOn then
            local seen = {}
            bobbyDistance = 999
            if espBuddyOn or avisoBuddyOn then
                for _, o in ipairs(workspace:GetDescendants()) do
                    if o:IsA("Model") and not isPlayerChar(o) then
                        if isBobby(o) then
                            seen[o] = true
                            local root = getRoot(o)
                            if root then
                                if espBuddyOn then
                                    makeEspObject(o, root, Color3.fromRGB(255, 80, 80), "BOBBY", "buddy", true)
                                end
                                if Camera then
                                    local d = math.floor((root.Position - Camera.CFrame.Position).Magnitude)
                                    if d < bobbyDistance then bobbyDistance = d end
                                end
                            end
                        elseif espBuddyOn and isNPC(o) then
                            seen[o] = true
                            local root = getRoot(o)
                            if root then
                                makeEspObject(o, root, Color3.fromRGB(255, 220, 50), string.upper(o.Name), "npc", false)
                            end
                        end
                    end
                end
            end
            if espPlayersOn then
                for _, pl in ipairs(P:GetPlayers()) do
                    if pl ~= lp and pl.Character then
                        local root = pl.Character:FindFirstChild("HumanoidRootPart") or getRoot(pl.Character)
                        if root then
                            seen[pl.Character] = true
                            makeEspObject(pl.Character, root, Color3.fromRGB(80, 255, 120), pl.Name, "player", false)
                        end
                    end
                end
            end
            if espHidingOn then
                for _, o in ipairs(workspace:GetDescendants()) do
                    if o:IsA("Model") or o:IsA("BasePart") then
                        local pr = o:FindFirstChildOfClass("ProximityPrompt")
                        if pr then
                            local at = string.lower(pr.ActionText or "")
                            local ot = string.lower(pr.ObjectText or "")
                            if at:find("hide") or at:find("esconder") or at:find("ocultar") or ot:find("hide") or ot:find("esconder") or ot:find("ocultar") or at:find("entrar") or ot:find("locker") or ot:find("armario") or at:find("enter") or ot:find("cabinet") then
                                local root = o:IsA("BasePart") and o or getRoot(o)
                                if root then
                                    seen[o] = true
                                    if not espObjects[o] then
                                        makeEspObject(o, root, TC, string.upper(pr.ObjectText or o.Name), "hiding", false)
                                    end
                                end
                            end
                        end
                    end
                end
            end
            if espTrashOn then
                for _, o in ipairs(workspace:GetDescendants()) do
                    if isTrash(o) then
                        seen[o] = true
                        local root = o:IsA("BasePart") and o or getRoot(o)
                        if root and not espObjects[o] then
                            local pr = o:FindFirstChildOfClass("ProximityPrompt")
                            makeEspObject(o, root, Color3.fromRGB(255, 165, 0), string.upper(pr and pr.ObjectText or "LIXO"), "trash", false)
                        end
                    end
                end
            end
            for m in pairs(espObjects) do
                if not seen[m] then removeEspFor(m) end
            end
            if avisoBuddyOn and bobbyDistance < 40 then
                mostrarAviso()
            end
        else
            for m in pairs(espObjects) do removeEspFor(m) end
        end
    end
end)

Conectar(R.RenderStepped, function()
    if not rodando then return end
    if not (espBuddyOn or espPlayersOn or espHidingOn or espTrashOn) then return end
    if not Camera then return end
    local cp = Camera.CFrame.Position
    for m, o in pairs(espObjects) do
        if not m or not m.Parent or not o.root or not o.root.Parent then
            removeEspFor(m)
        else
            local dist = math.floor((o.root.Position - cp).Magnitude)
            o.lbl.Text = o.name .. "\n" .. dist .. " studs"
        end
    end
end)
-- BLOCO 5/6 - Teleporte + Atravessar Portas + Invisibilidade Bobby

-- TP SUAVE COM PATHFINDING
local function smoothTeleport(targetPosition, duration)
    local char = lp.Character
    if not char then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end
    if hrp:GetAttribute("Teleporting") then return end
    
    hrp:SetAttribute("Teleporting", true)
    
    local path = PathfindingService:CreatePath({
        AgentRadius = 2,
        AgentHeight = 5,
        AgentCanJump = true,
        WaypointSpacing = 3
    })
    
    local waypoints = {}
    local success = pcall(function()
        path:ComputeAsync(hrp.Position, targetPosition)
    end)
    
    if success and path.Status == Enum.PathStatus.Success then
        waypoints = path:GetWaypoints()
    else
        local startPos = hrp.Position
        local distance = (targetPosition - startPos).Magnitude
        local numPoints = math.max(8, math.floor(distance / 5))
        for i = 0, numPoints do
            local t = i / numPoints
            local point = startPos:Lerp(targetPosition, t)
            local height = math.max(startPos.Y, targetPosition.Y) + 2
            point = Vector3.new(point.X, height, point.Z)
            table.insert(waypoints, {Position = point, Action = Enum.PathWaypointAction.Walk})
        end
    end
    
    local timePerWaypoint = duration / math.max(1, #waypoints)
    
    task.spawn(function()
        for i, wp in ipairs(waypoints) do
            if not rodando or not hrp or not hrp.Parent then break end
            if wp.Action == Enum.PathWaypointAction.Jump then
                pcall(function()
                    local hum = char:FindFirstChildOfClass("Humanoid")
                    if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
                end)
            end
            
            local nextPos = wp.Position
            if i < #waypoints then
                nextPos = waypoints[i + 1].Position
            end
            local lookAt = CFrame.new(hrp.Position, Vector3.new(nextPos.X, hrp.Position.Y, nextPos.Z))
            local targetCFrame = CFrame.new(wp.Position + Vector3.new(0, 3, 0)) * lookAt.Rotation
            local tw = T:Create(hrp, TweenInfo.new(timePerWaypoint, Enum.EasingStyle.Linear), {
                CFrame = targetCFrame
            })
            tw:Play()
            tw.Completed:Wait()
        end
        
        local finalTw = T:Create(hrp, TweenInfo.new(0.3, Enum.EasingStyle.Sine), {
            CFrame = CFrame.new(targetPosition + Vector3.new(0, 3, 0))
        })
        finalTw:Play()
        finalTw.Completed:Wait()
        hrp:SetAttribute("Teleporting", false)
    end)
end

-- ATRAVESSAR PORTAS (v13 - salva estado original)
local atravessarPortasOn = false
local portasCache = {}
local portasOriginais = {}

local function ehPortaReal(obj)
    if not obj:IsA("BasePart") then return false end
    local prompt = obj:FindFirstChildOfClass("ProximityPrompt")
    if not prompt then return false end
    local a = string.lower(prompt.ActionText or "")
    return a:find("aberto") or a:find("open") or a:find("toque") or a:find("tocar") or a:find("abrir")
end

local function coletarPortas()
    portasCache = {}
    portasOriginais = {}
    for _, obj in ipairs(workspace:GetDescendants()) do
        if obj:IsA("BasePart") and ehPortaReal(obj) then
            portasOriginais[obj] = obj.CanCollide
            table.insert(portasCache, obj)
        end
    end
end

local function aplicarPortas()
    for _, part in ipairs(portasCache) do
        if part and part.Parent then
            pcall(function() part.CanCollide = false end)
        end
    end
end

local function restaurarPortas()
    for part, orig in pairs(portasOriginais) do
        if part and part.Parent then
            pcall(function() part.CanCollide = orig end)
        end
    end
end

-- Loop para aplicar portas continuamente
Conectar(R.Heartbeat, function()
    if atravessarPortasOn then
        aplicarPortas()
    end
end)

-- INVISIBILIDADE BOBBY (baseada no script do usuário)
local invisivelOn = false
local partesOriginais = {}

local function coletarPartesVisiveis()
    partesOriginais = {}
    local char = lp.Character
    if not char then return end
    for _, obj in ipairs(char:GetDescendants()) do
        if obj:IsA("BasePart") and obj.Transparency == 0 then
            table.insert(partesOriginais, obj)
        end
    end
end

local function toggleTransparencia(ativar)
    for _, part in ipairs(partesOriginais) do
        if part and part.Parent then
            pcall(function()
                part.Transparency = ativar and 0.5 or 0
            end)
        end
    end
end

local function aplicarInvisibilidade()
    if not invisivelOn then return end
    
    local char = lp.Character
    if not char then return end
    
    local hrp = char:FindFirstChild("HumanoidRootPart")
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hrp or not hum then return end
    
    local cframeOriginal = hrp.CFrame
    local cameraOffsetOriginal = hum.CameraOffset
    local cframeVoid = cframeOriginal * CFrame.new(0, -200000, 0)
    local posicaoCompensada = cframeVoid:ToObjectSpace(cframeOriginal).Position
    
    hrp.CFrame = cframeVoid
    hum.CameraOffset = posicaoCompensada
    
    R.RenderStepped:Wait()
    
    if invisivelOn then
        hrp.CFrame = cframeOriginal
        hum.CameraOffset = cameraOffsetOriginal
    end
end

-- Hook no Heartbeat para invisibilidade
Conectar(R.Heartbeat, function()
    if invisivelOn then
        aplicarInvisibilidade()
    end
end)

-- Hook no CharacterAdded para re-coletar partes
Conectar(lp.CharacterAdded, function()
    invisivelOn = false
    coletarPartesVisiveis()
end)

-- Atalho 'G' para toggle rápido
Conectar(U.InputBegan, function(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode.G then
        invisivelOn = not invisivelOn
        toggleTransparencia(invisivelOn)
        print("[KRLLX] Invisibilidade: " .. tostring(invisivelOn))
    end
end)

-- Inicializa
coletarPartesVisiveis()

-- Função global para UI
_G.ToggleInvisibilidade = function(ativar)
    invisivelOn = ativar
    toggleTransparencia(ativar)
end
-- BLOCO 6/6 - Abas de Conteúdo + Animações + Splash Final

-- ABA 1: CRÉDITOS
local p0 = C("ScrollingFrame", {Size = UDim2.new(1,0,1,0), BackgroundTransparency = 1, ZIndex = 12, ScrollBarThickness = 3, ScrollBarImageColor3 = SCROLL_COL, ScrollBarImageTransparency = 0.15, CanvasSize = UDim2.new(0, 0, 0, 480), AutomaticCanvasSize = Enum.AutomaticSize.Y, ScrollingDirection = Enum.ScrollingDirection.Y}, pages[1])

C("TextLabel", {Size = UDim2.new(1,-20,0,18), Position = UDim2.fromOffset(10,4), BackgroundTransparency = 1, Text = INVITE, TextColor3 = LINK_BLUE, Font = Enum.Font.GothamBold, TextSize = 13, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 13}, p0)

local discCard = C("Frame", {Size = UDim2.new(1,-20,0,96), Position = UDim2.fromOffset(10,28), BackgroundColor3=BOX_BG, BackgroundTransparency=0, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,14)}, discCard)
AddPurpleStroke(discCard, 0.65, 1)
C("ImageLabel", {Size=UDim2.fromOffset(34,34), Position=UDim2.fromOffset(12,10), BackgroundTransparency=1, Image=POKE_ID, ScaleType=Enum.ScaleType.Fit, ZIndex=14}, discCard)
C("TextLabel", {Size=UDim2.new(1,-60,0,20), Position=UDim2.fromOffset(52,9), BackgroundTransparency=1, Text="KRLL X", TextColor3=W, Font=Enum.Font.GothamBold, TextSize=15, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, discCard)
C("TextLabel", {Size=UDim2.new(1,-60,0,16), Position=UDim2.fromOffset(52,29), BackgroundTransparency=1, Text="Discord invite link.", TextColor3=TEXT_MUTED, Font=Enum.Font.GothamMedium, TextSize=11, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, discCard)
local joinBtn = C("TextButton", {Size=UDim2.new(1,-24,0,30), Position=UDim2.fromOffset(12,54), BackgroundColor3=JOIN_GREEN, Text="Join", TextColor3=W, Font=Enum.Font.GothamBold, TextSize=14, ZIndex=14}, discCard)
C("UICorner", {CornerRadius=UDim.new(0,10)}, joinBtn)
PressScale(joinBtn, 0.97)
Conectar(joinBtn.MouseEnter, function() T:Create(joinBtn, TweenInfo.new(0.12), {BackgroundColor3 = JOIN_HOVER}):Play() end)
Conectar(joinBtn.MouseLeave, function() T:Create(joinBtn, TweenInfo.new(0.12), {BackgroundColor3 = JOIN_GREEN}):Play() end)
Conectar(joinBtn.MouseButton1Click, function()
    if setclipboard then setclipboard(INVITE) end
    joinBtn.Text = "Link copiado!"
    task.delay(1.2, function()
        if joinBtn and joinBtn.Parent then joinBtn.Text = "Join" end
    end)
end)

local ownCard = C("Frame", {Size = UDim2.new(1,-20,0,50), Position = UDim2.fromOffset(10,132), BackgroundColor3=BOX_BG, BackgroundTransparency=0, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,14)}, ownCard)
AddPurpleStroke(ownCard, 0.72, 1)
C("TextLabel", {Size=UDim2.new(1,-24,0,20), Position=UDim2.fromOffset(12,6), BackgroundTransparency=1, Text="Owner e Developer", TextColor3=W, Font=Enum.Font.GothamBold, TextSize=14, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, ownCard)
C("TextLabel", {Size=UDim2.new(1,-24,0,16), Position=UDim2.fromOffset(12,26), BackgroundTransparency=1, Text="KRLL X", TextColor3=TEXT_MUTED, Font=Enum.Font.GothamMedium, TextSize=11, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, ownCard)

local ccCard = C("Frame", {Size = UDim2.new(1,-20,0,68), Position = UDim2.fromOffset(10,190), BackgroundColor3=BOX_BG, BackgroundTransparency=0, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,14)}, ccCard)
AddPurpleStroke(ccCard, 0.72, 1)
C("TextLabel", {Size=UDim2.new(1,-24,0,20), Position=UDim2.fromOffset(12,6), BackgroundTransparency=1, Text="Content Creators", TextColor3=W, Font=Enum.Font.GothamBold, TextSize=14, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, ccCard)
C("TextLabel", {Size=UDim2.new(1,-24,0,16), Position=UDim2.fromOffset(12,26), BackgroundTransparency=1, Text="DEVR 777", TextColor3=TEXT_MUTED, Font=Enum.Font.GothamMedium, TextSize=11, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, ccCard)
C("TextLabel", {Size=UDim2.new(1,-24,0,16), Position=UDim2.fromOffset(12,43), BackgroundTransparency=1, Text="KRHG SCRIPTS", TextColor3=TEXT_MUTED, Font=Enum.Font.GothamMedium, TextSize=11, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, ccCard)

local verCard = C("Frame", {Size = UDim2.new(1,-20,0,68), Position = UDim2.fromOffset(10,266), BackgroundColor3=BOX_BG, BackgroundTransparency=0, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,14)}, verCard)
AddPurpleStroke(verCard, 0.72, 1)
C("TextLabel", {Size=UDim2.new(1,-24,0,20), Position=UDim2.fromOffset(12,6), BackgroundTransparency=1, Text="Versao:", TextColor3=W, Font=Enum.Font.GothamBold, TextSize=14, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, verCard)
C("TextLabel", {Size=UDim2.new(1,-24,0,16), Position=UDim2.fromOffset(12,26), BackgroundTransparency=1, Text="V18.33", TextColor3=TEXT_MUTED, Font=Enum.Font.GothamMedium, TextSize=11, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, verCard)
C("TextLabel", {Size=UDim2.new(1,-24,0,14), Position=UDim2.fromOffset(12,43), BackgroundTransparency=1, Text="Hub multi-mapas em desenvolvimento", TextColor3=TEXT_MUTED, Font=Enum.Font.GothamMedium, TextSize=10.5, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, verCard)

local tmpBox = C("Frame", {Size=UDim2.new(1,-20,0,118), Position = UDim2.fromOffset(10,342), BackgroundColor3=BOX_BG, BackgroundTransparency=0, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,14)}, tmpBox)
AddPurpleStroke(tmpBox, 0.72, 1)
C("TextLabel", {Size=UDim2.new(1,-24,0,20), Position=UDim2.fromOffset(12,8), BackgroundTransparency=1, Text=getT("tempo"), TextColor3=W, Font=Enum.Font.GothamBold, TextSize=13, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, tmpBox)
C("TextLabel", {Size=UDim2.new(1,-24,0,82), Position=UDim2.fromOffset(12,28), BackgroundTransparency=1, Text=getT("desc"), TextColor3=TEXT_MUTED, Font=Enum.Font.GothamMedium, TextSize=11, TextWrapped=true, TextXAlignment=Enum.TextXAlignment.Left, TextYAlignment=Enum.TextYAlignment.Top, ZIndex=14}, tmpBox)

-- ABA 2: PRINCIPAL
local scMain = C("ScrollingFrame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, ZIndex=12, ScrollBarThickness=3, ScrollBarImageColor3=SCROLL_COL, CanvasSize=UDim2.new(0,0,0,410), AutomaticCanvasSize=Enum.AutomaticSize.Y}, pages[2])
Csl(scMain, "fov", 10, 70, 120, 70, function(v) fovAtual = v end)
Ctg(scMain, "fullbright", "fullbright_d", 65, function(o) if o then fullbrightOn() else fullbrightOff() end end)
Ctg(scMain, "aviso_buddy", "aviso_buddy_d", 120, function(o) avisoBuddyOn = o end)
Ctg(scMain, "anti_afk", "anti_afk_d", 175, function(o) antiAfkOn = o end)
Ctg(scMain, "atravessarPortas", "atravessarPortasDesc", 230, function(o)
    atravessarPortasOn = o
    if o then coletarPortas() else restaurarPortas() end
end, false)
Csl(scMain, "vel", 285, 16, 150, 16, function(v) velocidadeAtual = v end)
Csl(scMain, "pulo", 340, 50, 150, 50, function(v) puloAtual = v; applyJump() end)

-- ABA 3: ESP
local scESP = C("ScrollingFrame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, ZIndex=12, ScrollBarThickness=3, ScrollBarImageColor3=SCROLL_COL, CanvasSize=UDim2.new(0,0,0,240), AutomaticCanvasSize=Enum.AutomaticSize.Y}, pages[3])
Ctg(scESP, "esp_buddy", "esp_buddy_d", 10, function(o) espBuddyOn = o end)
Ctg(scESP, "esp_players", "esp_players_d", 65, function(o) espPlayersOn = o end)
Ctg(scESP, "esp_hiding", "esp_hiding_d", 120, function(o) espHidingOn = o end)
Ctg(scESP, "esp_lixo", "esp_lixo_d", 175, function(o) espTrashOn = o end)

-- ABA 4: TELEPORTE
local scTP = C("ScrollingFrame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, ZIndex=12, ScrollBarThickness=3, ScrollBarImageColor3=SCROLL_COL, CanvasSize=UDim2.new(0,0,0,150), AutomaticCanvasSize=Enum.AutomaticSize.Y}, pages[4])

local tpCard = C("Frame", {Size = UDim2.new(1, -20, 0, 90), Position = UDim2.fromOffset(10, 8), BackgroundColor3 = BOX_BG, BackgroundTransparency = 0, ZIndex = 13}, scTP)
C("UICorner", {CornerRadius=UDim.new(0,14)}, tpCard)
AddPurpleStroke(tpCard, 0.72, 1)
C("TextLabel", {Size = UDim2.new(1, -16, 0, 20), Position = UDim2.fromOffset(8, 8), BackgroundTransparency = 1, Text = getT("tpPorta"), TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 14, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 14}, tpCard)
C("TextLabel", {Size = UDim2.new(1, -16, 0, 30), Position = UDim2.fromOffset(8, 30), BackgroundTransparency = 1, Text = getT("tpPortaDesc"), TextColor3 = TEXT_MUTED, Font = Enum.Font.GothamMedium, TextSize = 10, TextWrapped = true, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 14}, tpCard)
local tpBtn = C("TextButton", {Size = UDim2.new(1, -24, 0, 32), Position = UDim2.fromOffset(12, 62), BackgroundColor3 = ACCENT, Text = "Teleportar", TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 13, ZIndex = 14}, tpCard)
C("UICorner", {CornerRadius=UDim.new(0,10)}, tpBtn)
PressScale(tpBtn, 0.97)
Conectar(tpBtn.MouseEnter, function() T:Create(tpBtn, TweenInfo.new(0.12), {BackgroundColor3 = PURPLE_BRIGHT}):Play() end)
Conectar(tpBtn.MouseLeave, function() T:Create(tpBtn, TweenInfo.new(0.12), {BackgroundColor3 = ACCENT}):Play() end)
Conectar(tpBtn.MouseButton1Click, function()
    local targetPosition = Vector3.new(-0.660825252532959, 2.9999990463256836, 110.71226501464844)
    smoothTeleport(targetPosition, 5.0)
    tpBtn.Text = "Indo..."
    tpBtn.BackgroundColor3 = JOIN_GREEN
    task.delay(5.5, function()
        if tpBtn and tpBtn.Parent then
            tpBtn.Text = "Teleportar"
            tpBtn.BackgroundColor3 = ACCENT
        end
    end)
end)

-- ABA 5: STEALTH (Invisibilidade Bobby)
local scStealth = C("ScrollingFrame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, ZIndex=12, ScrollBarThickness=3, ScrollBarImageColor3=SCROLL_COL, CanvasSize=UDim2.new(0,0,0,150), AutomaticCanvasSize=Enum.AutomaticSize.Y}, pages[5])
Ctg(scStealth, "invisivel", "invisivelDesc", 10, function(o)
    _G.ToggleInvisibilidade(o)
end, false)

-- ANIMAÇÕES DE JANELA
local function PosCentro()
    local cam = workspace.CurrentCamera
    local vps = cam and cam.ViewportSize or Vector2.new(1280, 720)
    local x = math.clamp((vps.X - WIN_W) / 2, 0, math.max(0, vps.X - WIN_W))
    local y = math.clamp((vps.Y - WIN_H) / 2, 0, math.max(0, vps.Y - WIN_H))
    return UDim2.fromOffset(x, y)
end

local function SetElementosInternosVisiveis(v)
    sb.Visible = v; ca.Visible = v; divisorRoxo.Visible = v; divisorGlow.Visible = v
end

local function MostrarCabecalho()
    hdLogo.Visible = true; hdTitle.Visible = true; hdSub.Visible = true; hdLine.Visible = true
    mBtn.Visible = true; cBtn.Visible = true
    barShine.Visible = false; barVer.Visible = false; barName.Visible = false; mp.Visible = false
end

local function MostrarBarrinha()
    hdLogo.Visible = false; hdTitle.Visible = false; hdSub.Visible = false; hdLine.Visible = false
    mBtn.Visible = false; cBtn.Visible = false
    barShine.Visible = true; barVer.Visible = true; barName.Visible = true; mp.Visible = true
end

local function AbrirDeCima(tabIndex)
    if estado == "aberto" then return end
    estado = "aberto"; animToken = animToken + 1
    if tabIndex and pages[tabIndex] then ChangeTab(tabIndex, true) end
    mf.BackgroundColor3 = WIN_BG; mf.BackgroundTransparency = WIN_TRANS; mfGrad.Enabled = true
    mf.Size = UDim2.fromOffset(WIN_W, WIN_H); tb.Size = UDim2.new(1, 0, 0, HDR_H)
    mfCorner.CornerRadius = UDim.new(0, 18); mfScale.Scale = 1
    SetElementosInternosVisiveis(true); MostrarCabecalho()
    if not savedMfPos then savedMfPos = PosCentro() end
    mf.Position = UDim2.new(savedMfPos.X.Scale, savedMfPos.X.Offset, 0, -(WIN_H + 20))
    mf.Visible = true
    mfTween = T:Create(mf, TweenInfo.new(0.45, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position = savedMfPos})
    mfTween:Play()
end

local function MinimizarNova()
    if estado ~= "aberto" then return end
    estado = "minimizado"; animToken = animToken + 1
    local meuToken = animToken; local posX = mf.Position.X
    mfTween = T:Create(mf, TweenInfo.new(0.24, Enum.EasingStyle.Sine, Enum.EasingDirection.In), {Position = UDim2.new(posX.Scale, posX.Offset, 0, -(WIN_H + 30))})
    mfTween:Play()
    task.delay(0.24, function()
        if meuToken ~= animToken then return end
        if not mf or not mf.Parent then return end
        SetElementosInternosVisiveis(false); mfGrad.Enabled = false
        mf.BackgroundColor3 = DB; mf.BackgroundTransparency = BAR_TRANS
        mf.Size = UDim2.fromOffset(BAR_W, BAR_H); tb.Size = UDim2.new(1, 0, 0, BAR_H)
        mfCorner.CornerRadius = UDim.new(1, 0); MostrarBarrinha()
        mf.Position = UDim2.new(savedMbPos.X.Scale, savedMbPos.X.Offset, 0, -(BAR_H + 20))
        mfTween = T:Create(mf, TweenInfo.new(0.24, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position = savedMbPos})
        mfTween:Play()
    end)
end

local function AbrirDaBarrinha(tabIndex)
    if estado ~= "minimizado" then return end
    estado = "aberto"; animToken = animToken + 1
    local meuToken = animToken; local posX = mf.Position.X
    mfTween = T:Create(mf, TweenInfo.new(0.18, Enum.EasingStyle.Sine, Enum.EasingDirection.In), {Position = UDim2.new(posX.Scale, posX.Offset, 0, -(BAR_H + 30))})
    mfTween:Play()
    task.delay(0.18, function()
        if meuToken ~= animToken then return end
        if not mf or not mf.Parent then return end
        if tabIndex and pages[tabIndex] then ChangeTab(tabIndex, true) end
        mf.BackgroundColor3 = WIN_BG; mf.BackgroundTransparency = WIN_TRANS; mfGrad.Enabled = true
        mf.Size = UDim2.fromOffset(WIN_W, WIN_H); tb.Size = UDim2.new(1, 0, 0, HDR_H)
        mfCorner.CornerRadius = UDim.new(0, 18); mfScale.Scale = 1
        SetElementosInternosVisiveis(true); MostrarCabecalho()
        if not savedMfPos then savedMfPos = PosCentro() end
        mf.Position = UDim2.new(savedMfPos.X.Scale, savedMfPos.X.Offset, 0, -(WIN_H + 20))
        mfTween = T:Create(mf, TweenInfo.new(0.32, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position = savedMfPos})
        mfTween:Play()
    end)
end

_G_AbrirDaBarrinha = AbrirDaBarrinha

local function FecharK()
    if estado == "fechado" then return end
    local alt = mf.Size.Y.Offset; estado = "fechado"; animToken = animToken + 1
    local meuToken = animToken; local posX = mf.Position.X
    mfTween = T:Create(mf, TweenInfo.new(0.24, Enum.EasingStyle.Sine, Enum.EasingDirection.In), {Position = UDim2.new(posX.Scale, posX.Offset, 0, -(alt + 30))})
    mfTween:Play()
    task.delay(0.24, function()
        if meuToken ~= animToken then return end
        if not mf or not mf.Parent then return end
        mf.Visible = false; mfScale.Scale = 1; mfTween = nil
    end)
end

local function DestruirTudo()
    LimparConexoes()
    _G_KrllxTogglePainel = nil
    _G_KrllxAbrirNaAba = nil
    _G_AbrirDaBarrinha = nil
    _G.ToggleInvisibilidade = nil
    if sg and sg.Parent then sg:Destroy() end
end

local function AbrirPainel(tabIndex)
    if estado == "minimizado" then AbrirDaBarrinha(tabIndex) else AbrirDeCima(tabIndex) end
end

_G_KrllxTogglePainel = function()
    if estado == "aberto" then FecharK()
    elseif estado == "minimizado" then AbrirDaBarrinha()
    else AbrirDeCima() end
end

_G_KrllxAbrirNaAba = function(tabIndex) AbrirPainel(tabIndex) end

Conectar(mp.MouseButton1Click, function() AbrirDaBarrinha() end)
Conectar(mBtn.MouseButton1Click, function() MinimizarNova() end)
Conectar(cBtn.MouseButton1Click, function() DestruirTudo() end)
PressScale(mp, 0.9); PressScale(mBtn, 0.9); PressScale(cBtn, 0.9)

-- SPLASH FINAL
task.delay(28, function()
    if ig and ig.Parent then ig:Destroy() end
end)

task.spawn(function()
    local splashActive = true
    local topFloating = false; local botFloating = false; local titleFloating = false
    local topFloatStart = 0; local botFloatStart = 0; local titleFloatStart = 0

    Conectar(R.RenderStepped, function()
        if not rodando or not splashActive or not ig or not ig.Parent then return end
        local elapsed = os.clock()
        if topFloating then
            local dt = elapsed - topFloatStart
            topPanelImg.Position = UDim2.new(topTargetPos.X.Scale, topTargetPos.X.Offset, topTargetPos.Y.Scale, topTargetPos.Y.Offset + math.sin(dt * 1.8) * 8)
            topPanelImg.Rotation = math.sin(dt * 1.4) * 1.5
        end
        if botFloating then
            local dt = elapsed - botFloatStart
            botPanelImg.Position = UDim2.new(botTargetPos.X.Scale, botTargetPos.X.Offset, botTargetPos.Y.Scale, botTargetPos.Y.Offset + math.sin(dt * 1.8 + 1.2) * 8)
            botPanelImg.Rotation = math.sin(dt * 1.4 + 0.8) * 1.5
        end
        if titleFloating then
            local dt = elapsed - titleFloatStart
            lc.Position = UDim2.new(0.5, 0, 0.5, math.sin(dt * 1.8) * 7)
            lc.Rotation = math.sin(dt * 1.4) * 1.2
        end
    end)

    T:Create(ig, TweenInfo.new(1.4, Enum.EasingStyle.Sine), {BackgroundTransparency=0.30}):Play()
    task.wait(1.4)
    T:Create(auraTop, TweenInfo.new(1.4, Enum.EasingStyle.Sine), {BackgroundTransparency=0.1}):Play()
    T:Create(auraBot, TweenInfo.new(1.4, Enum.EasingStyle.Sine), {BackgroundTransparency=0.1}):Play()
    task.wait(1.0)

    task.spawn(function()
        while rodando and ig and ig.Parent and splashActive do
            T:Create(auraTop, TweenInfo.new(1.7, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {BackgroundTransparency=0.35}):Play()
            T:Create(auraBot, TweenInfo.new(1.7, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {BackgroundTransparency=0.35}):Play()
            task.wait(1.7)
            if not splashActive then break end
            T:Create(auraTop, TweenInfo.new(1.7, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {BackgroundTransparency=0.1}):Play()
            T:Create(auraBot, TweenInfo.new(1.7, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {BackgroundTransparency=0.1}):Play()
            task.wait(1.7)
        end
    end)

    local twTopUp = T:Create(topPanelImg, TweenInfo.new(1.1, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position = topTargetPos})
    twTopUp:Play(); twTopUp.Completed:Wait(); topFloating = true; topFloatStart = os.clock(); task.wait(0.15)

    local twBotUp = T:Create(botPanelImg, TweenInfo.new(1.1, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position = botTargetPos})
    twBotUp:Play(); twBotUp.Completed:Wait(); botFloating = true; botFloatStart = os.clock(); task.wait(0.3)

    local twTitleIn = T:Create(lc, TweenInfo.new(1.1, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position = UDim2.new(0.5, 0, 0.5, 0)})
    twTitleIn:Play(); twTitleIn.Completed:Wait(); titleFloating = true; titleFloatStart = os.clock(); task.wait(0.2)

    T:Create(splashShine, TweenInfo.new(1.0, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {Offset = Vector2.new(1, 0)}):Play()
    T:Create(tvStroke, TweenInfo.new(0.4, Enum.EasingStyle.Sine), {Transparency = 0, Thickness = 5}):Play()
    T:Create(tvTitle, TweenInfo.new(0.4, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {TextSize = 105}):Play()

    task.delay(0.45, function()
        if tvStroke and tvStroke.Parent then
            T:Create(tvStroke, TweenInfo.new(0.8, Enum.EasingStyle.Sine), {Transparency = 1, Thickness = 2}):Play()
        end
        if tvTitle and tvTitle.Parent then
            T:Create(tvTitle, TweenInfo.new(0.6, Enum.EasingStyle.Sine), {TextSize = 95}):Play()
        end
    end)

    task.wait(2.8)
    topFloating = false; botFloating = false; titleFloating = false

    T:Create(topPanelImg, TweenInfo.new(1.0, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {Position = UDim2.new(0.24, 0, 2.5, 0), Rotation = 0}):Play()
    task.wait(0.22)
    T:Create(botPanelImg, TweenInfo.new(1.0, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {Position = UDim2.new(0.76, 0, 2.8, 0), Rotation = 0}):Play()
    T:Create(lc, TweenInfo.new(1.0, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {Position = UDim2.new(0.5, 0, -0.6, 0), Rotation = 0}):Play()

    task.wait(1.0)
    splashActive = false
    T:Create(auraTop, TweenInfo.new(1.2, Enum.EasingStyle.Sine), {BackgroundTransparency=1}):Play()
    T:Create(auraBot, TweenInfo.new(1.2, Enum.EasingStyle.Sine), {BackgroundTransparency=1}):Play()
    T:Create(coreTop, TweenInfo.new(1.2, Enum.EasingStyle.Sine), {BackgroundTransparency=1}):Play()
    T:Create(coreBot, TweenInfo.new(1.2, Enum.EasingStyle.Sine), {BackgroundTransparency=1}):Play()
    T:Create(ig, TweenInfo.new(1.2, Enum.EasingStyle.Sine), {BackgroundTransparency=1}):Play()
    task.wait(1.2)
    if ig and ig.Parent then ig:Destroy() end
    
    if mf and mf.Parent and estado == "fechado" then
        AbrirDeCima()
    end
end)

if pokeFloatBtn and pokeFloatBtn.Parent then
    pokeFloatBtn.Visible = true
end
