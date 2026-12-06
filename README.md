-- K R L L X - V18.02 BOBBY'S DAYCARE
-- Criado por YGOR | Ajudante: Vinicius
-- Script otimizado para [CAPÍTULO 3] Creche do Bobby [Terror]

local P, R, U, T = game:GetService("Players"), game:GetService("RunService"), game:GetService("UserInputService"), game:GetService("TweenService")
local L = game:GetService("Lighting")
local MarketplaceService = game:GetService("MarketplaceService")
local VirtualUser = game:GetService("VirtualUser")
local RS = game:GetService("ReplicatedStorage")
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
        pcall(function() if conn and typeof(conn) == "RBXScriptConnection" then conn:Disconnect() end end)
    end
    Conexoes = {}
end

pcall(function()
    if pg:FindFirstChild("KRLLX_UI") then pg.KRLLX_UI:Destroy() end
    local h = gethui and gethui()
    if h and h:FindFirstChild("KRLLX_UI") then h.KRLLX_UI:Destroy() end
end)

local sg = Instance.new("ScreenGui")
sg.Name = "KRLLX_UI"; sg.IgnoreGuiInset = true; sg.ResetOnSpawn = false; sg.DisplayOrder = 999
local hui = nil
pcall(function() hui = gethui() end)
if hui and typeof(hui) == "Instance" then sg.Parent = hui else sg.Parent = pg end

local function C(c, p, f) local o = Instance.new(c); for k, v in pairs(p) do o[k] = v end; o.Parent = f; return o end

local TC = Color3.fromRGB(100, 200, 255)
local W = Color3.new(1, 1, 1)
local DB = Color3.fromRGB(20, 20, 20)

local op = false
local savedMbPos = UDim2.new(0.5, -175, 0, 50)
local exName = identifyexecutor and identifyexecutor() or "Mobile"
local mapName = game.Name
local gameId = game.PlaceId
if gameId == 0 then gameId = game.GameId end
local pcallSuccess, gameInfo = pcall(function() return MarketplaceService:GetProductInfo(gameId) end)
if pcallSuccess and gameInfo and gameInfo.Name and gameInfo.Name ~= "" then mapName = gameInfo.Name end
local AI = "rbxthumb://type=Avatar&id="..lp.UserId.."&w=420&h=420"
local POKE_ID = "rbxassetid://81020759420821"
local Lang = "pt"
local L_UI = {
    pt = {
        creditos = "CREDITOS", principal = "PRINCIPAL", esp = "ESP", anti = "ANTI",
        fov = "FOV", fov_d = "Ajusta o campo de visão (70-120)",
        fullbright = "Fullbright", fullbright_d = "Ilumina o mapa inteiro",
        aviso_buddy = "Aviso Buddy", aviso_buddy_d = "Avisa quando o Bobby chegar perto (40 studs)",
        esp_buddy = "ESP Buddy", esp_buddy_d = "Marca o Bobby (vermelho)",
        esp_players = "ESP Players", esp_players_d = "Marca sobreviventes (verde)",
        esp_hiding = "ESP Esconderijos", esp_hiding_d = "Marca armários (ciano)",
        esp_lixo = "ESP Lixo", esp_lixo_d = "Marca SÓ lixos no chão (laranja)",
        anti_afk = "Anti-AFK", anti_afk_d = "Evita ser expulso por inatividade",
        mapa = "MAPA", tempo = "TEMPO DE CRIACAO", desc = "Esse Script foi desenvolvido em 7 ou 8 meses de muito trabalho e dedicacao.",
        online = "Jogadores online",
        criador = "criador: YGOR", ajudante = "ajudante: Vinicius",
        fechar_titulo = "FECHAR O K R L L X?", sim = "SIM", nao = "NAO",
        loading = "Carregando..."
    },
    en = {
        creditos = "CREDITS", principal = "MAIN", esp = "ESP", anti = "ANTI",
        fov = "FOV", fov_d = "Adjusts field of view (70-120)",
        fullbright = "Fullbright", fullbright_d = "Light up the whole map",
        aviso_buddy = "Buddy Alert", aviso_buddy_d = "Alerts when Bobby gets close (40 studs)",
        esp_buddy = "ESP Buddy", esp_buddy_d = "Marks Bobby (red)",
        esp_players = "Players ESP", esp_players_d = "Marks survivors (green)",
        esp_hiding = "Hiding Spots ESP", esp_hiding_d = "Marks lockers (cyan)",
        esp_lixo = "Trash ESP", esp_lixo_d = "Marks ONLY floor trash (orange)",
        anti_afk = "Anti-AFK", anti_afk_d = "Prevents kick for inactivity",
        mapa = "MAP", tempo = "CREATION TIME", desc = "This Script was developed over 7 or 8 months of hard work and dedication.",
        online = "Players online",
        criador = "creator: YGOR", ajudante = "helper: Vinicius",
        fechar_titulo = "CLOSE K R L L X?", sim = "YES", nao = "NO",
        loading = "Loading..."
    }
}

local uiTexts = {}
local function getT(key) return L_UI[Lang][key] or key end

local frames=0; local lastTime=os.clock()
-- SPLASH
local ig=C("Frame",{Size=UDim2.fromScale(1,1),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=1,ZIndex=10000},sg)
local function makeFullGlow(rot, thickness)
    local f = C("Frame", {Size=UDim2.fromScale(1,1), Position=UDim2.fromScale(0,0), BackgroundColor3=TC, BackgroundTransparency=1, ZIndex=10001, BorderSizePixel=0}, ig)
    local g = Instance.new("UIGradient"); g.Rotation = rot; g.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0, 0), NumberSequenceKeypoint.new(thickness * 0.4, 0.8), NumberSequenceKeypoint.new(thickness, 1), NumberSequenceKeypoint.new(1, 1)}); g.Parent = f
    return f
end
local gTop = makeFullGlow(90, 0.04); local gBot = makeFullGlow(270, 0.04)
local lc=C("Frame",{Size=UDim2.fromOffset(300,120),Position=UDim2.new(0.5, 0, 1.5, 0),AnchorPoint=Vector2.new(0.5,0.5),BackgroundTransparency=1,ZIndex=10002},ig)
C("TextLabel",{Size=UDim2.new(1,0,0,75),BackgroundTransparency=1,Text="KRLL X",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=70,TextXAlignment=Enum.TextXAlignment.Center,ZIndex=10003},lc)
C("TextLabel",{Size=UDim2.new(1,0,0,50),Position=UDim2.new(0,0,0,70),BackgroundTransparency=1,Text="V18.02",TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=45,TextXAlignment=Enum.TextXAlignment.Center,ZIndex=10003},lc)

-- FPS
local fpsBox=C("Frame",{Size=UDim2.fromOffset(115,50),Position=UDim2.new(1,-130,0,10),BackgroundColor3=DB,BackgroundTransparency=0.3,ZIndex=10000},sg)
C("UICorner",{CornerRadius=UDim.new(0,10)},fpsBox); C("UIStroke",{Color=TC, Thickness=1, Transparency=0.5}, fpsBox)
local fpsLabel = C("TextLabel",{Size=UDim2.new(1,-10,1,0),Position=UDim2.fromOffset(10,0),BackgroundTransparency=1,Text="FPS: --\nPLAYERS: --",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=10001},fpsBox)
local fpsDrag, fpsStart, fpsOrig = false, nil, nil
Conectar(fpsBox.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then fpsDrag = true; fpsStart = i.Position; fpsOrig = fpsBox.Position end end)
Conectar(U.InputChanged, function(i) if fpsDrag and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local delta = i.Position - fpsStart; local cam = workspace.CurrentCamera; if not cam then return end; local vps = cam.ViewportSize; local scaleX, scaleY = fpsOrig.X.Scale, fpsOrig.Y.Scale; local absX = (vps.X * scaleX) + fpsOrig.X.Offset + delta.X; local absY = (vps.Y * scaleY) + fpsOrig.Y.Offset + delta.Y; local sizeX, sizeY = fpsBox.AbsoluteSize.X, fpsBox.AbsoluteSize.Y; if vps.X > sizeX then absX = math.clamp(absX, 0, vps.X - sizeX) else absX = 0 end; if vps.Y > sizeY then absY = math.clamp(absY, 0, vps.Y - sizeY) else absY = 0 end; fpsBox.Position = UDim2.new(scaleX, absX - (vps.X * scaleX), scaleY, absY - (vps.Y * scaleY)) end end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then fpsDrag = false end end)
Conectar(R.RenderStepped, function()
    if not rodando then return end
    frames=frames+1
    if os.clock()-lastTime>=1 then
        fpsLabel.Text = "FPS: "..frames.."\nPLAYERS: "..#P:GetPlayers()
        frames=0; lastTime=os.clock()
    end
end)
-- MENU BAR
local mb=C("Frame",{Size=UDim2.fromOffset(350,20),Position=savedMbPos,BackgroundColor3=DB,BackgroundTransparency=0.4,Visible=false,ZIndex=999,ClipsDescendants=true},sg)
C("UICorner",{CornerRadius=UDim.new(0,10)},mb)
local shine = C("Frame", {Size=UDim2.new(0, 50, 1, 0), Position=UDim2.new(-1, 0, 0, 0), BackgroundColor3=Color3.fromRGB(200, 230, 255), BackgroundTransparency=0.5, ZIndex=998}, mb)
local shGrad = Instance.new("UIGradient"); shGrad.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0, 1),NumberSequenceKeypoint.new(0.5, 0),NumberSequenceKeypoint.new(1, 1)}); shGrad.Parent = shine
task.spawn(function() while rodando and mb.Parent do shine.Position = UDim2.new(-1, 0, 0, 0); local tw = T:Create(shine, TweenInfo.new(1.5, Enum.EasingStyle.Linear), {Position = UDim2.new(1.5, 0, 0, 0)}); tw:Play(); tw.Completed:Wait(); task.wait(2.5) end end)
C("TextLabel",{Size=UDim2.fromOffset(50,20),Position=UDim2.fromOffset(15,0),BackgroundTransparency=1,Text="V18.02",TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=11,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=1000},mb)
C("TextLabel",{Size=UDim2.fromScale(1,1),BackgroundTransparency=1,Text="K R L L X",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=14,ZIndex=1000},mb)
local mp=C("TextButton",{Size=UDim2.fromOffset(40,20),Position=UDim2.new(1,-45,0,0),BackgroundTransparency=1,Text="≡",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=18,TextXAlignment=Enum.TextXAlignment.Center,TextYAlignment=Enum.TextYAlignment.Center,ZIndex=1001},mb)
local dM,sM,oM=false,nil,nil
Conectar(mb.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then local mouse = i.Position; local mpPos = mp.AbsolutePosition; local mpSize = mp.AbsoluteSize; if mouse.X >= mpPos.X and mouse.X <= mpPos.X + mpSize.X and mouse.Y >= mpPos.Y and mouse.Y <= mpPos.Y + mpSize.Y then return end; dM=true;sM=i.Position;oM=mb.Position end end)
Conectar(U.InputChanged, function(i) if dM and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local delta=i.Position-sM; local cam=workspace.CurrentCamera; if not cam then return end; local vps=cam.ViewportSize; local scaleX,scaleY=oM.X.Scale,oM.Y.Scale; local absX=(vps.X*scaleX)+oM.X.Offset+delta.X; local absY=(vps.Y*scaleY)+oM.Y.Offset+delta.Y; local sizeX,sizeY=mb.AbsoluteSize.X,mb.AbsoluteSize.Y; if vps.X>sizeX then absX=math.clamp(absX,0,vps.X-sizeX) else absX=0 end; if vps.Y>sizeY then absY=math.clamp(absY,36,vps.Y-sizeY) else absY=36 end; mb.Position=UDim2.new(scaleX,absX-(vps.X*scaleX),scaleY,absY-(vps.Y*scaleY)); savedMbPos=mb.Position end end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dM=false end end)

-- PAINEL
local mf=C("Frame",{Size=UDim2.fromOffset(500,300),Position=UDim2.new(.5,-250,.5,-150),BackgroundColor3=DB,BackgroundTransparency=0.35,Visible=false,ZIndex=10},sg)
C("UICorner",{CornerRadius=UDim.new(0,20)},mf)

local tb=C("Frame",{Size=UDim2.new(1,0,0,50),BackgroundTransparency=1,ZIndex=11},mf)
pcall(function() C("ImageLabel",{Size=UDim2.fromOffset(35,35),Position=UDim2.fromOffset(8,7),BackgroundTransparency=1,Image=POKE_ID,ScaleType=Enum.ScaleType.Fit,ZIndex=12},tb) end)
C("TextLabel",{Size=UDim2.fromOffset(150,20),Position=UDim2.fromOffset(50,15),BackgroundTransparency=1,Text="K R L L X",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=18,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},tb)
C("TextLabel",{Size=UDim2.fromOffset(150,15),Position=UDim2.fromOffset(8,33),BackgroundTransparency=1,Text="MAPA: "..mapName,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=10,TextXAlignment=Enum.TextXAlignment.Left,TextTruncate=Enum.TextTruncate.AtEnd,ZIndex=12},tb)
local mBtn=C("TextButton",{Size=UDim2.fromOffset(35,35),Position=UDim2.new(1,-75,0,7.5),BackgroundTransparency=1,Text="-",TextColor3=W,Font=Enum.Font.GothamBold,TextSize=24,ZIndex=12},tb)
local cBtn=C("TextButton",{Size=UDim2.fromOffset(35,35),Position=UDim2.new(1,-40,0,7.5),BackgroundTransparency=1,Text="X",TextColor3=TC,Font=Enum.Font.GothamBold,TextSize=22,ZIndex=12},tb)

local sb=C("Frame",{Size=UDim2.new(0,130,1,-75),Position=UDim2.fromOffset(15,60),BackgroundColor3=DB,BackgroundTransparency=0.5,ZIndex=11},mf)
C("UICorner",{CornerRadius=UDim.new(0,16)},sb)
local ca=C("Frame",{Size=UDim2.new(1,-165,1,-75),Position=UDim2.fromOffset(150,60),BackgroundColor3=Color3.fromRGB(15,15,15),BackgroundTransparency=0.6,ZIndex=11},mf)
C("UICorner",{CornerRadius=UDim.new(0,16)},ca)
-- 4 ABAS
local tabs = {}
local tabNames = {"creditos", "principal", "esp", "anti"}
local tabIcons = {
    creditos = "rbxassetid://108257502910949",
    principal = "rbxassetid://73672364355291",
    esp = "rbxassetid://109715023501388",
    anti = "rbxassetid://109756843849644"
}
for i, key in ipairs(tabNames) do
    local isActive = (i == 1)
    local btn = C("TextButton",{Size=UDim2.new(1,-20,0,30),Position=UDim2.fromOffset(10, 10 + (i-1)*34),BackgroundColor3=isActive and TC or Color3.fromRGB(50,50,50),Text="       "..getT(key),TextColor3=isActive and DB or W,Font=Enum.Font.GothamBlack,TextSize=12,ZIndex=13,TextXAlignment=Enum.TextXAlignment.Left},sb)
    C("UICorner",{CornerRadius=UDim.new(0,8)},btn)
    if tabIcons[key] then
        pcall(function() C("ImageLabel",{Size=UDim2.fromOffset(16,16),Position=UDim2.fromOffset(6,7),BackgroundTransparency=1,Image=tabIcons[key],ScaleType=Enum.ScaleType.Fit,ZIndex=14},btn) end)
    end
    tabs[i] = btn
    table.insert(uiTexts, {obj = btn, key = key, type = "Text"})
end
local pages = {}
for i = 1, 4 do pages[i] = C("Frame", {Size = UDim2.new(1,0,1,0), BackgroundTransparency = 1, Visible = (i==1), ZIndex = 12}, ca) end
local function ChangeTab(index)
    for i, btn in ipairs(tabs) do
        local active = (i == index)
        T:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = active and TC or Color3.fromRGB(50,50,50), TextColor3 = active and DB or W}):Play()
        pages[i].Visible = active
    end
end
for i, btn in ipairs(tabs) do Conectar(btn.MouseButton1Click, function() ChangeTab(i) end) end

-- HELPERS UI
local aS=nil
Conectar(U.InputChanged, function(i) if aS and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local sx=math.clamp((i.Position.X-aS.b.AbsolutePosition.X)/aS.b.AbsoluteSize.X,0,1);aS.f.Size=UDim2.new(sx,0,1,0);local v=math.floor(aS.m+(aS.x-aS.m)*sx);aS.l.Text=aS.t..": "..v;aS.c(v) end end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then aS=nil end end)

local function Ctg(p,tKey,dKey,y,cb,defOn)
    local f=C("Frame",{Size=UDim2.new(1,-10,0,45),Position=UDim2.fromOffset(5,y),BackgroundTransparency=1,ZIndex=12},p)
    local tObj = C("TextLabel",{Size=UDim2.new(1,-50,0,18),Position=UDim2.fromOffset(0,2),BackgroundTransparency=1,Text=getT(tKey),TextColor3=W,Font=Enum.Font.GothamBold,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},f)
    local dObj = C("TextLabel",{Size=UDim2.new(1,-50,0,14),Position=UDim2.fromOffset(0,20),BackgroundTransparency=1,Text=getT(dKey),TextColor3=Color3.fromRGB(150,150,150),Font=Enum.Font.GothamMedium,TextSize=9,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},f)
    table.insert(uiTexts, {obj = tObj, key = tKey, type = "Text"}); table.insert(uiTexts, {obj = dObj, key = dKey, type = "Text"})
    local s=C("TextButton",{Size=UDim2.fromOffset(40,20),Position=UDim2.new(1,-45,.5,-10),BackgroundColor3=Color3.fromRGB(60,60,60),Text="",ZIndex=13},f); C("UICorner",{CornerRadius=UDim.new(1,0)},s)
    local c=C("Frame",{Size=UDim2.fromOffset(16,16),Position=UDim2.new(0,2,.5,-8),BackgroundColor3=W,ZIndex=14},s); C("UICorner",{CornerRadius=UDim.new(1,0)},c)
    local o=defOn or false; if o then s.BackgroundColor3=TC;c.Position=UDim2.new(1,-18,.5,-8) end
    cb(o)
    Conectar(s.MouseButton1Click, function()
        o=not o
        T:Create(s,TweenInfo.new(.2),{BackgroundColor3=o and TC or Color3.fromRGB(60,60,60)}):Play()
        T:Create(c,TweenInfo.new(.2),{Position=o and UDim2.new(1,-18,.5,-8) or UDim2.new(0,2,.5,-8)}):Play()
        cb(o)
    end)
end

local function Csl(p,tKey,y,mn,mx,df,cb)
    local f=C("Frame",{Size=UDim2.new(1,-10,0,50),Position=UDim2.fromOffset(5,y),BackgroundTransparency=1,ZIndex=12},p)
    local l=C("TextLabel",{Size=UDim2.new(1,0,0,15),BackgroundTransparency=1,Text=getT(tKey)..": "..df,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},f)
    table.insert(uiTexts, {obj = l, key = tKey, type = "Slider", val = df})
    local b=C("Frame",{Size=UDim2.new(1,0,0,12),Position=UDim2.fromOffset(0,25),BackgroundColor3=Color3.fromRGB(60,60,60),ZIndex=13},f); C("UICorner",{CornerRadius=UDim.new(1,0)},b)
    local fl=C("Frame",{Size=UDim2.new((df-mn)/(mx-mn),0,1,0),BackgroundColor3=TC,ZIndex=14},b); C("UICorner",{CornerRadius=UDim.new(1,0)},fl)
    Conectar(b.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then aS={b=b,f=fl,l=l,m=mn,x=mx,t=getT(tKey),c=cb,key=tKey}; local sx=math.clamp((i.Position.X-b.AbsolutePosition.X)/b.AbsoluteSize.X,0,1);fl.Size=UDim2.new(sx,0,1,0);local v=math.floor(mn+(mx-mn)*sx);l.Text=getT(tKey)..": "..v;cb(v) end end)
end
-- ============ FUNCIONALIDADES ============

-- FOV
local fovAtual = 70
Conectar(R.RenderStepped, function()
    if Camera and Camera.FieldOfView ~= fovAtual then
        Camera.FieldOfView = fovAtual
    end
end)

-- FULLBRIGHT
local savedLighting = nil
local savedEffects = {}
local savedAtmosphere = nil
local savedSky = nil
local function fullbrightOn()
    if not savedLighting then
        savedLighting = {
            Brightness = L.Brightness, Ambient = L.Ambient, OutdoorAmbient = L.OutdoorAmbient,
            ClockTime = L.ClockTime, FogStart = L.FogStart, FogEnd = L.FogEnd, FogColor = L.FogColor,
            GlobalShadows = L.GlobalShadows, EnvironmentDiffuseScale = L.EnvironmentDiffuseScale,
            EnvironmentSpecularScale = L.EnvironmentSpecularScale
        }
    end
    L.Brightness = 2; L.Ambient = Color3.new(1,1,1); L.OutdoorAmbient = Color3.new(1,1,1)
    L.ClockTime = 14; L.FogStart = 100000; L.FogEnd = 1000000; L.FogColor = Color3.new(1,1,1)
    L.GlobalShadows = false; L.EnvironmentDiffuseScale = 1; L.EnvironmentSpecularScale = 1
    for _, e in ipairs(L:GetChildren()) do
        if e:IsA("Atmosphere") then
            pcall(function() if not savedAtmosphere then savedAtmosphere = e:Clone() end end); e:Destroy()
        elseif e:IsA("Sky") then
            pcall(function() if not savedSky then savedSky = e:Clone() end end); e:Destroy()
        elseif e:IsA("PostEffect") then
            savedEffects[e] = e.Enabled; e.Enabled = false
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
    pcall(function() if savedAtmosphere and not L:FindFirstChildOfClass("Atmosphere") then savedAtmosphere:Clone().Parent = L end end)
    pcall(function() if savedSky and not L:FindFirstChildOfClass("Sky") then savedSky:Clone().Parent = L end end)
    for e, en in pairs(savedEffects) do if e and e.Parent then e.Enabled = en end end
    savedEffects = {}
end

-- ANTI-AFK
local antiAfkOn = false
local afkTimer = 0
Conectar(R.Heartbeat, function(dt)
    if antiAfkOn then
        afkTimer = afkTimer + dt
        if afkTimer >= 10 then
            afkTimer = 0
            pcall(function() VirtualUser:CaptureController(); VirtualUser:ClickButton2(Vector2.new(0, 0)) end)
            pcall(function() U:MouseClick(Enum.UserInputType.MouseButton1, Vector2.new(100, 100), false) end)
        end
    else
        afkTimer = 0
    end
end)
-- ============ ESP ============
local espBuddyOn = false
local espPlayersOn = false
local espHidingOn = false
local espTrashOn = false
local avisoBuddyOn = false
local espObjects = {}
local bobbyDistance = 999

local BLACKLIST = {"coreviewmodel", "seat", "carried", "flashlight", "bomb", "fuseshake", "fusheshake", "viewmodel", "arrivingvan", "cutscenevan"}

-- Móveis/objetos que NÃO são lixo
local FURNITURE_BLACKLIST = {
    "chair", "cadeira", "table", "mesa", "stool", "banco", "seat", "bench",
    "desk", "armario", "armário", "locker", "cabinet", "van", "car", "truck",
    "bus", "door", "porta", "gate", "portao", "portão", "vent", "shelf",
    "prateleira", "box", "caixa", "crate", "bucket", "balde", "plant", "planta",
    "flower", "flor", "pot", "vaso", "lamp", "lampada", "lâmpada", "light",
    "luz", "tv", "computer", "computador", "phone", "telefone", "radio", "radio_",
    "toy", "brinquedo", "balloon", "billy", "button", "key", "battery", "baterias",
    "first", "aid", "kit", "turkey", "salt", "milk", "fixture", "block", "rock",
    "pedra", "tree", "arvore", "árvore", "pumpkin", "abobora", "abóbora", "corn",
    "milho", "basket", "cesta", "jar", "vidro", "glass", "cup", "caneca"
}

-- Palavras que indicam LIXO real
local TRASH_KEYWORDS = {
    "trash", "lixo", "litter", "garbage", "junk", "debris", "wrapper",
    "embalagem", "paper", "papel", "piece", "bit", "scrap", "rubbish",
    "pickup_trash", "trashpile", "trash_pile", "pile", "bag", "saco",
    "bottle", "garrafa", "can_", "lata", "napkin", "guardanapo", "stain",
    "mancha", "spill", "sujeira", "dirt", "sujidade", "crumple", "amassado"
}

local function getRoot(model)
    if model:IsA("Model") then
        if model.PrimaryPart then return model.PrimaryPart end
        local hrp = model:FindFirstChild("HumanoidRootPart")
        if hrp then return hrp end
        for _, d in ipairs(model:GetDescendants()) do
            if d:IsA("BasePart") then return d end
        end
    elseif model:IsA("BasePart") then
        return model
    end
    return nil
end

local function isPlayerChar(model)
    for _, pl in ipairs(P:GetPlayers()) do
        if pl.Character == model then return true end
    end
    return false
end

local function isBobby(model)
    if not model:IsA("Model") then return false end
    if not model:FindFirstChildOfClass("Humanoid") then return false end
    if isPlayerChar(model) then return false end
    local name = string.lower(model.Name)
    if name ~= "monster" then return false end
    local folder = workspace:FindFirstChild("ChapterRuntime")
    if folder and model:IsDescendantOf(folder) then return true end
    return false
end

local function isNPC(model)
    if not model:IsA("Model") then return false end
    if not model:FindFirstChildOfClass("Humanoid") then return false end
    if isPlayerChar(model) then return false end
    local name = string.lower(model.Name)
    local path = string.lower(model:GetFullName())
    for _, bad in ipairs(BLACKLIST) do
        if path:find(bad) then return false end
    end
    if name == "npc_girl" or name == "npc_janitor" then return true end
    if name == "rig" and path:find("mini_billy") then return true end
    return false
end

-- Só marca LIXO real: prompt "pegar" + keyword de lixo no nome/caminho + SEM keyword de móvel
local function isTrash(obj)
    if not (obj:IsA("Model") or obj:IsA("BasePart")) then return false end
    local prompt = obj:FindFirstChildOfClass("ProximityPrompt")
    if not prompt then return false end
    local actionText = string.lower(prompt.ActionText or "")
    if actionText ~= "pegar" and actionText ~= "pick" and actionText ~= "pick up" and actionText ~= "pegue" then
        return false
    end
    local name = string.lower(obj.Name)
    local path = string.lower(obj:GetFullName())
    local objectText = string.lower(prompt.ObjectText or "")
    -- Exclui móveis/objetos não-lixo
    for _, bad in ipairs(FURNITURE_BLACKLIST) do
        if name:find(bad) or path:find(bad) or objectText:find(bad) then
            return false
        end
    end
    -- Inclui só se tiver keyword de lixo
    for _, good in ipairs(TRASH_KEYWORDS) do
        if name:find(good) or path:find(good) then
            return true
        end
    end
    return false
end

local function removeEspFor(model)
    local o = espObjects[model]
    if o then
        if o.hl and o.hl.Parent then o.hl:Destroy() end
        if o.bb and o.bb.Parent then o.bb:Destroy() end
        espObjects[model] = nil
    end
end

local function makeEspObject(model, root, color, nameText, kind, isBobbyFlag)
    if espObjects[model] then return end
    local hl = Instance.new("Highlight")
    hl.FillColor = color; hl.OutlineColor = color
    hl.FillTransparency = isBobbyFlag and 0.2 or 0.5
    hl.OutlineTransparency = 0
    hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
    hl.Parent = model
    local bb = Instance.new("BillboardGui")
    bb.Size = UDim2.new(0, isBobbyFlag and 280 or 220, 0, isBobbyFlag and 50 or 40)
    bb.StudsOffset = Vector3.new(0, isBobbyFlag and 4 or 3, 0)
    bb.AlwaysOnTop = true
    bb.Adornee = root
    bb.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    bb.Parent = model
    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, 0, 1, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text = nameText
    lbl.Font = Enum.Font.GothamBlack
    lbl.TextSize = isBobbyFlag and 18 or 14
    lbl.TextColor3 = color
    lbl.TextStrokeColor3 = Color3.new(0, 0, 0)
    lbl.TextStrokeTransparency = 0
    lbl.TextWrapped = true
    lbl.Parent = bb
    espObjects[model] = {hl=hl, bb=bb, lbl=lbl, root=root, kind=kind, name=nameText, isBobby=isBobbyFlag}
end
-- AVISO BUDDY (pequeno no topo, 40 studs)
local avisoFrame = Instance.new("Frame")
avisoFrame.Size = UDim2.fromOffset(180, 32)
avisoFrame.Position = UDim2.new(0.5, -90, 0, 8)
avisoFrame.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
avisoFrame.BackgroundTransparency = 1
avisoFrame.Visible = false
avisoFrame.ZIndex = 50
avisoFrame.Parent = sg
Instance.new("UICorner", avisoFrame).CornerRadius = UDim.new(0, 8)
Instance.new("UIStroke", avisoFrame).Color = Color3.fromRGB(255, 50, 50)
Instance.new("UIStroke", avisoFrame).Thickness = 1

local avisoLabel = Instance.new("TextLabel")
avisoLabel.Size = UDim2.new(1, -10, 1, 0)
avisoLabel.BackgroundTransparency = 1
avisoLabel.Text = "BOBBY PERTO!"
avisoLabel.Font = Enum.Font.GothamBold
avisoLabel.TextSize = 14
avisoLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
avisoLabel.TextStrokeColor3 = Color3.new(0, 0, 0)
avisoLabel.TextStrokeTransparency = 0
avisoLabel.ZIndex = 51
avisoLabel.Parent = avisoFrame

local avisoCooldown = false
local function mostrarAviso()
    if avisoCooldown then return end
    avisoCooldown = true
    avisoFrame.Visible = true
    avisoFrame.BackgroundTransparency = 0.15
    T:Create(avisoFrame, TweenInfo.new(0.15), {BackgroundTransparency = 0.15}):Play()
    task.wait(0.2)
    T:Create(avisoFrame, TweenInfo.new(0.15), {BackgroundTransparency = 0.5}):Play()
    task.wait(0.2)
    T:Create(avisoFrame, TweenInfo.new(0.15), {BackgroundTransparency = 0.15}):Play()
    task.wait(0.2)
    T:Create(avisoFrame, TweenInfo.new(0.15), {BackgroundTransparency = 0.5}):Play()
    task.wait(0.2)
    T:Create(avisoFrame, TweenInfo.new(0.15), {BackgroundTransparency = 0.15}):Play()
    task.wait(1.5)
    T:Create(avisoFrame, TweenInfo.new(0.4), {BackgroundTransparency = 1}):Play()
    task.wait(0.4)
    avisoFrame.Visible = false
    task.delay(6, function() avisoCooldown = false end)
end

-- Scan loop
task.spawn(function()
    while rodando and sg.Parent do
        task.wait(0.5)
        if espBuddyOn or espPlayersOn or espHidingOn or espTrashOn or avisoBuddyOn then
            local seen = {}
            bobbyDistance = 999

            if espBuddyOn or avisoBuddyOn then
                for _, obj in ipairs(workspace:GetDescendants()) do
                    if obj:IsA("Model") and not isPlayerChar(obj) then
                        if isBobby(obj) then
                            seen[obj] = true
                            if espBuddyOn then
                                local root = getRoot(obj)
                                if root then
                                    makeEspObject(obj, root, Color3.fromRGB(255, 0, 0), "BOBBY", "buddy", true)
                                    if Camera then
                                        local dist = math.floor((root.Position - Camera.CFrame.Position).Magnitude)
                                        if dist < bobbyDistance then bobbyDistance = dist end
                                    end
                                end
                            else
                                if Camera then
                                    local root = getRoot(obj)
                                    if root then
                                        local dist = math.floor((root.Position - Camera.CFrame.Position).Magnitude)
                                        if dist < bobbyDistance then bobbyDistance = dist end
                                    end
                                end
                            end
                        elseif espBuddyOn and isNPC(obj) then
                            seen[obj] = true
                            local root = getRoot(obj)
                            if root then
                                makeEspObject(obj, root, Color3.fromRGB(255, 220, 50), string.upper(obj.Name), "npc", false)
                            end
                        end
                    end
                end
            end

            if espPlayersOn then
                for _, pl in ipairs(P:GetPlayers()) do
                    if pl ~= lp then
                        local char = pl.Character
                        if char then
                            local root = char:FindFirstChild("HumanoidRootPart") or getRoot(char)
                            if root then
                                seen[char] = true
                                makeEspObject(char, root, Color3.fromRGB(60, 255, 120), pl.Name, "player", false)
                            end
                        end
                    end
                end
            end

            if espHidingOn then
                for _, obj in ipairs(workspace:GetDescendants()) do
                    if obj:IsA("Model") or obj:IsA("BasePart") then
                        local isHiding = false
                        local prompt = obj:FindFirstChildOfClass("ProximityPrompt")
                        if prompt then
                            local actionText = string.lower(prompt.ActionText or "")
                            local objectText = string.lower(prompt.ObjectText or "")
                            if actionText:find("hide") or actionText:find("esconder") or actionText:find("ocultar") or
                               objectText:find("hide") or objectText:find("esconder") or objectText:find("ocultar") or
                               actionText:find("entrar") or objectText:find("locker") or objectText:find("armário") or
                               actionText:find("enter") or objectText:find("cabinet") then
                                isHiding = true
                            end
                        end
                        if isHiding then
                            local root = obj:IsA("BasePart") and obj or getRoot(obj)
                            if root then
                                seen[obj] = true
                                if not espObjects[obj] then
                                    local displayName = prompt and (prompt.ObjectText or obj.Name) or obj.Name
                                    makeEspObject(obj, root, Color3.fromRGB(0, 255, 255), string.upper(displayName), "hiding", false)
                                end
                            end
                        end
                    end
                end
            end

            if espTrashOn then
                for _, obj in ipairs(workspace:GetDescendants()) do
                    if isTrash(obj) then
                        seen[obj] = true
                        local root = obj:IsA("BasePart") and obj or getRoot(obj)
                        if root then
                            if not espObjects[obj] then
                                local prompt = obj:FindFirstChildOfClass("ProximityPrompt")
                                local displayName = "LIXO"
                                if prompt and prompt.ObjectText and prompt.ObjectText ~= "" then
                                    displayName = string.upper(prompt.ObjectText)
                                end
                                makeEspObject(obj, root, Color3.fromRGB(255, 165, 0), displayName, "trash", false)
                            end
                        end
                    end
                end
            end

            for m, o in pairs(espObjects) do
                if not seen[m] then removeEspFor(m) end
            end

            if avisoBuddyOn and bobbyDistance < 40 then
                mostrarAviso()
            end
        else
            for m, o in pairs(espObjects) do removeEspFor(m) end
        end
    end
end)

-- RenderStepped: só nome + studs
Conectar(R.RenderStepped, function()
    if not rodando then return end
    if not (espBuddyOn or espPlayersOn or espHidingOn or espTrashOn) then return end
    if not Camera then return end
    local cp = Camera.CFrame.Position
    for model, o in pairs(espObjects) do
        if not model or not model.Parent or not o.root or not o.root.Parent then
            removeEspFor(model)
        else
            local dist = math.floor((o.root.Position - cp).Magnitude)
            o.lbl.Text = o.name .. "\n" .. dist .. " studs"
        end
    end
end)
-- ABA CRÉDITOS
local p0 = C("ScrollingFrame",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,ZIndex=12,ScrollBarThickness=4,ScrollBarImageColor3=TC,CanvasSize=UDim2.new(0, 0, 0, 450)},pages[1])
local avBox=C("Frame",{Size=UDim2.fromOffset(80,80),Position=UDim2.fromOffset(15,15),BackgroundColor3=W,ZIndex=13},p0); C("UICorner",{CornerRadius=UDim.new(0,10)},avBox); C("ImageLabel",{Size=UDim2.new(1,-4,1,-4),Position=UDim2.fromOffset(2,2),BackgroundTransparency=1,Image=AI,ZIndex=14},avBox)
local crdBox=C("Frame",{Size=UDim2.new(1,-115,0,80),Position=UDim2.fromOffset(105,15),BackgroundColor3=Color3.fromRGB(50,50,50),BackgroundTransparency=0.2,ZIndex=13},p0); C("UICorner",{CornerRadius=UDim.new(0,10)},crdBox)
C("TextLabel",{Size=UDim2.new(1,0,0,20),Position=UDim2.fromOffset(0,8),BackgroundTransparency=1,Text=getT("creditos"),TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=14,ZIndex=14},crdBox)
C("TextLabel",{Size=UDim2.new(1,0,0,20),Position=UDim2.fromOffset(0,32),BackgroundTransparency=1,Text=getT("criador"),TextColor3=W,Font=Enum.Font.GothamBold,TextSize=12,ZIndex=14},crdBox)
C("TextLabel",{Size=UDim2.new(1,0,0,20),Position=UDim2.fromOffset(0,52),BackgroundTransparency=1,Text=getT("ajudante"),TextColor3=W,Font=Enum.Font.GothamBold,TextSize=12,ZIndex=14},crdBox)
local mapContainer = C("Frame",{Size=UDim2.new(1,-30,0,195),Position=UDim2.fromOffset(15,105),BackgroundColor3=Color3.fromRGB(50,50,50),BackgroundTransparency=0.2,ZIndex=13},p0); C("UICorner",{CornerRadius=UDim.new(0,10)},mapContainer)
local mapPhotoBox = C("Frame",{Size=UDim2.new(1,-20,0,130),Position=UDim2.fromOffset(10,10),BackgroundTransparency=1,ClipsDescendants=true,ZIndex=14},mapContainer); C("UICorner",{CornerRadius=UDim.new(0,8)},mapPhotoBox)
local loadingTxt = C("TextLabel",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,Text=getT("loading"),TextColor3=Color3.fromRGB(150,150,150),Font=Enum.Font.GothamBold,TextSize=12,ZIndex=14},mapPhotoBox)
local mapImg = C("ImageLabel",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,ScaleType=Enum.ScaleType.Crop,ZIndex=15},mapPhotoBox)
task.spawn(function()
    if pcallSuccess and gameInfo and gameInfo.IconImageAssetId and gameInfo.IconImageAssetId ~= 0 then mapImg.Image = "rbxthumb://type=Asset&id="..gameInfo.IconImageAssetId.."&w=420&h=420" else mapImg.Image = "rbxthumb://type=GameIcon&id="..gameId.."&w=420&h=420" end
    task.wait(1); if loadingTxt and loadingTxt.Parent then loadingTxt:Destroy() end
end)
task.delay(4, function() if loadingTxt and loadingTxt.Parent then loadingTxt:Destroy() end end)
C("TextLabel",{Size=UDim2.new(1,-20,0,25),Position=UDim2.fromOffset(10,145),BackgroundTransparency=1,Text=mapName,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=14,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=14},mapContainer)
C("TextLabel",{Size=UDim2.new(1,-20,0,20),Position=UDim2.fromOffset(10,165),BackgroundTransparency=1,Text=#P:GetPlayers().." "..getT("online"),TextColor3=TC,Font=Enum.Font.GothamMedium,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=14},mapContainer)

-- ABA PRINCIPAL (FOV + Fullbright + Aviso Buddy)
local p1 = pages[2]
local sc1=C("ScrollingFrame",{Size=UDim2.new(1,-10,1,-10),Position=UDim2.fromOffset(5,5),BackgroundTransparency=1,ScrollBarThickness=4,ScrollBarImageColor3=TC,CanvasSize=UDim2.fromOffset(0,160)},p1)
Csl(sc1, "fov", 10, 70, 120, 70, function(v) fovAtual = v end)
Ctg(sc1, "fullbright", "fullbright_d", 65, function(o) if o then fullbrightOn() else fullbrightOff() end end)
Ctg(sc1, "aviso_buddy", "aviso_buddy_d", 110, function(o) avisoBuddyOn = o end)

-- ABA ESP (4 toggles)
local p2 = pages[3]
local sc2=C("ScrollingFrame",{Size=UDim2.new(1,-10,1,-10),Position=UDim2.fromOffset(5,5),BackgroundTransparency=1,ScrollBarThickness=4,ScrollBarImageColor3=TC,CanvasSize=UDim2.fromOffset(0,220)},p2)
Ctg(sc2, "esp_buddy", "esp_buddy_d", 10, function(o) espBuddyOn = o end)
Ctg(sc2, "esp_players", "esp_players_d", 60, function(o) espPlayersOn = o end)
Ctg(sc2, "esp_hiding", "esp_hiding_d", 110, function(o) espHidingOn = o end)
Ctg(sc2, "esp_lixo", "esp_lixo_d", 160, function(o) espTrashOn = o end)

-- ABA ANTI
local p3 = pages[4]
local sc3=C("ScrollingFrame",{Size=UDim2.new(1,-10,1,-10),Position=UDim2.fromOffset(5,5),BackgroundTransparency=1,ScrollBarThickness=4,ScrollBarImageColor3=TC,CanvasSize=UDim2.fromOffset(0,60)},p3)
Ctg(sc3, "anti_afk", "anti_afk_d", 10, function(o) antiAfkOn = o end)
-- LOGICA GERAL
local function TUI()
    op = not op
    if op then
        T:Create(mb, TweenInfo.new(0.35, Enum.EasingStyle.Quart, Enum.EasingDirection.InOut), {BackgroundTransparency = 1, Position = UDim2.new(savedMbPos.X.Scale, savedMbPos.X.Offset, savedMbPos.Y.Scale - 0.08, savedMbPos.Y.Offset)}):Play()
        task.delay(0.35, function() if mb and mb.Parent then mb.Visible = false; mb.BackgroundTransparency = 0.4 end end)
        mf.Visible = true; mf.Position = UDim2.new(0.5, -250, 1.2, 0); mf.BackgroundTransparency = 0.35
        T:Create(mf, TweenInfo.new(0.5, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = UDim2.new(0.5, -250, 0.5, -150)}):Play()
    else
        local cT = T:Create(mf, TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position = UDim2.new(0.5, -250, 1.2, 0)})
        cT:Play()
        cT.Completed:Connect(function()
            if mf and mf.Parent then mf.Visible = false end
            mb.Visible = true; mb.BackgroundTransparency = 1
            mb.Position = UDim2.new(savedMbPos.X.Scale, savedMbPos.X.Offset, savedMbPos.Y.Scale - 0.08, savedMbPos.Y.Offset)
            T:Create(mb, TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = savedMbPos, BackgroundTransparency = 0.4}):Play()
        end)
    end
end
Conectar(mp.MouseButton1Click, function() TUI() end)
Conectar(mBtn.MouseButton1Click, function() TUI() end)

-- ARRASTAR PAINEL
local dr,ds2,dp=false,nil,nil
Conectar(tb.InputBegan, function(i)
    if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then
        local pos=i.Position; if pos.X>mBtn.AbsolutePosition.X then return end
        dr=true; ds2=i.Position; dp=Vector2.new(mf.AbsolutePosition.X, mf.AbsolutePosition.Y)
    end
end)
Conectar(U.InputChanged, function(i)
    if dr and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then
        local cam=workspace.CurrentCamera; if not cam then return end
        local vps=cam.ViewportSize
        local newX = math.clamp(dp.X + (i.Position.X - ds2.X), 0, math.max(0, vps.X - mf.AbsoluteSize.X))
        local newY = math.clamp(dp.Y + (i.Position.Y - ds2.Y), 0, math.max(0, vps.Y - mf.AbsoluteSize.Y))
        mf.Position = UDim2.fromOffset(newX, newY)
    end
end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dr=false end end)

-- CONFIRMACAO DE FECHAMENTO
local cG2=C("Frame",{Size=UDim2.fromOffset(300,180),Position=UDim2.new(.5,-150,.5,-90),BackgroundColor3=DB,BackgroundTransparency=0.1,Visible=false,ZIndex=10000},sg); C("UICorner",{CornerRadius=UDim.new(0,16)},cG2); C("UIStroke",{Color=TC,Thickness=1.5},cG2)
C("TextLabel",{Size=UDim2.new(1,-20,0,60),Position=UDim2.fromOffset(10,10),BackgroundTransparency=1,Text=getT("fechar_titulo"),TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=15,TextWrapped=true,ZIndex=10001,TextXAlignment=Enum.TextXAlignment.Center},cG2)
local yB=C("TextButton",{Size=UDim2.fromOffset(110,35),Position=UDim2.new(0,20,1,-50),BackgroundTransparency=1,Text=getT("sim"),TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=16,ZIndex=10001},cG2)
local nB=C("TextButton",{Size=UDim2.fromOffset(110,35),Position=UDim2.new(1,-130,1,-50),BackgroundTransparency=1,Text=getT("nao"),TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=16,ZIndex=10001},cG2)
Conectar(cBtn.MouseButton1Click, function() cG2.Visible=true; cG2.Position = UDim2.new(0.5, -150, 1.2, 0); T:Create(cG2, TweenInfo.new(0.4, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, -150, 0.5, -90)}):Play() end)
Conectar(nB.MouseButton1Click, function() local cT = T:Create(cG2, TweenInfo.new(0.2), {Position=UDim2.new(0.5, -150, 1.2, 0)}); cT:Play(); cT.Completed:Connect(function() cG2.Visible=false end) end)
Conectar(yB.MouseButton1Click, function() LimparConexoes(); sg:Destroy(); avisoFrame:Destroy() end)

-- SPLASH ANIMADO
task.spawn(function()
    local splashActive = true
    pcall(function()
        T:Create(ig, TweenInfo.new(1.5), {BackgroundTransparency=0.3}):Play(); task.wait(1.5)
        T:Create(gTop, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2}):Play()
        T:Create(gBot, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2}):Play()
        task.wait(2.0)
        task.spawn(function()
            while rodando and ig.Parent and splashActive do
                T:Create(gTop, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.6}):Play()
                T:Create(gBot, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.6}):Play()
                task.wait(1.5)
                if not splashActive then break end
                T:Create(gTop, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2}):Play()
                T:Create(gBot, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2}):Play()
                task.wait(1.5)
            end
        end)
        local tw1 = T:Create(lc, TweenInfo.new(1.2, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, 0, 0.5, 0)})
        tw1:Play(); tw1.Completed:Wait(); task.wait(0.8)
        local tw2 = T:Create(lc, TweenInfo.new(1.0, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.25, 0, 0.5, 0)})
        tw2:Play(); tw2.Completed:Wait(); task.wait(0.5)
        pcall(function()
            local pokeImg = C("ImageLabel", {Size = UDim2.fromOffset(280, 280), Position = UDim2.new(0.82, -140, 1.5, 0), AnchorPoint = Vector2.new(0.5, 0.5), BackgroundTransparency = 1, Image = POKE_ID, ScaleType = Enum.ScaleType.Fit, ZIndex = 10003}, ig)
            T:Create(pokeImg, TweenInfo.new(1.0, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = UDim2.new(0.82, -140, 0.5, 0)}):Play()
            task.wait(3.0)
            T:Create(pokeImg, TweenInfo.new(1.0, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position = UDim2.new(0.82, -140, 1.5, 0)}):Play()
            task.wait(1); pokeImg:Destroy()
        end)
        local tw3 = T:Create(lc, TweenInfo.new(1.2, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, 0, 0.5, 0)})
        tw3:Play(); tw3.Completed:Wait(); task.wait(1.0)
        splashActive = false; task.wait(0.1)
        T:Create(gTop, TweenInfo.new(1.5), {BackgroundTransparency=1}):Play()
        T:Create(gBot, TweenInfo.new(1.5), {BackgroundTransparency=1}):Play()
        T:Create(ig, TweenInfo.new(1.5), {BackgroundTransparency=1}):Play()
        local tw4 = T:Create(lc, TweenInfo.new(1.2, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position=UDim2.new(0.5, 0, -0.5, 0)})
        tw4:Play(); task.wait(1.2); ig:Destroy()
    end)
    if not mf.Visible then TUI() end
end)
