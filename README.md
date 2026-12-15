--[[
    FF — Otimizador visual (Volleyball Legends)
    Piso/paredes cinza sem cor, só linhas brancas, sem efeitos de cartas.
]]

local ENV = (getgenv and getgenv()) or _G
if ENV.__FF_LOADED then return end
ENV.__FF_LOADED = true

local Players          = game:GetService("Players")
local Lighting         = game:GetService("Lighting")
local UserInputService = game:GetService("UserInputService")
local TweenService     = game:GetService("TweenService")
local Workspace        = game:GetService("Workspace")
local StarterGui       = game:GetService("StarterGui")

local PLACE_ID_VOLLEY = 73956553001240
if game.PlaceId ~= PLACE_ID_VOLLEY then return end

local player    = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local CONFIG = {
    lote = 120,
    pausaLote = 0.06,
    jitter = 0.04,
    desligarCeu = true,
    desligarLuzes = true,
    removerPBR = true,
    tudoCinza = true,
    cinza = Color3.fromRGB(128, 128, 128),
    esconderCards = true,
}

-- ============================================================
-- FASTFLAGS
-- ============================================================
local function setFlag(nome, valor)
    local ok = false
    if type(setfflag) == "function" then
        ok = pcall(function() setfflag(nome, tostring(valor)) end)
    elseif type(FFlag) == "table" then
        ok = pcall(function() FFlag[nome] = tostring(valor) end)
    elseif type(getgenv().setfflag) == "function" then
        ok = pcall(function() getgenv().setfflag(nome, tostring(valor)) end)
    end
    return ok
end

local FLAGS_TEXTURA = {
    { nome = "DFIntTextureQualityOverride", valor = 0 },
    { nome = "DFFlagTextureQualityOverrideEnabled", valor = true },
    { nome = "DFIntMaxFrameBufferSize", valor = 256 },
    { nome = "DFIntDebugFRMQualityLevelOverride", valor = 1 },
}

local function aplicarFastFlagsTextura()
    local aplicados = 0
    for i = 1, #FLAGS_TEXTURA do
        local f = FLAGS_TEXTURA[i]
        if setFlag(f.nome, f.valor) then aplicados = aplicados + 1 end
    end
    return aplicados
end

local function reverterFastFlagsTextura()
    setFlag("DFIntTextureQualityOverride", 10)
    setFlag("DFFlagTextureQualityOverrideEnabled", false)
    setFlag("DFIntMaxFrameBufferSize", 0)
    setFlag("DFIntDebugFRMQualityLevelOverride", 0)
end

-- ============================================================
-- UI (FF)
-- ============================================================
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "FF"
screenGui.ResetOnSpawn = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.Parent = playerGui

local painel = Instance.new("Frame")
painel.Size = UDim2.new(0, 120, 0, 84)
painel.Position = UDim2.new(0, 20, 0, 20)
painel.BackgroundColor3 = Color3.fromRGB(26, 18, 40)
painel.BackgroundTransparency = 0.05
painel.BorderSizePixel = 0
painel.ClipsDescendants = true
painel.Parent = screenGui

local cantos = Instance.new("UICorner")
cantos.CornerRadius = UDim.new(0, 10)
cantos.Parent = painel

local borda = Instance.new("UIStroke")
borda.Color = Color3.fromRGB(138, 76, 255)
borda.Thickness = 1.2
borda.Transparency = 0.3
borda.Parent = painel

local botao = Instance.new("TextButton")
botao.Size = UDim2.new(1, -12, 0, 28)
botao.Position = UDim2.new(0, 6, 0, 8)
botao.BackgroundColor3 = Color3.fromRGB(55, 55, 65)
botao.BorderSizePixel = 0
botao.Text = "OFF"
botao.TextColor3 = Color3.fromRGB(230, 230, 230)
botao.Font = Enum.Font.GothamBold
botao.TextSize = 11
botao.AutoButtonColor = false
botao.Parent = painel

local cantosBtn = Instance.new("UICorner")
cantosBtn.CornerRadius = UDim.new(0, 8)
cantosBtn.Parent = botao

local strokeBtn = Instance.new("UIStroke")
strokeBtn.Color = Color3.fromRGB(120, 120, 130)
strokeBtn.Thickness = 1.2
strokeBtn.Transparency = 0.35
strokeBtn.Parent = botao

local botaoPixel = Instance.new("TextButton")
botaoPixel.Size = UDim2.new(1, -12, 0, 28)
botaoPixel.Position = UDim2.new(0, 6, 0, 44)
botaoPixel.BackgroundColor3 = Color3.fromRGB(55, 55, 65)
botaoPixel.BorderSizePixel = 0
botaoPixel.Text = "PX"
botaoPixel.TextColor3 = Color3.fromRGB(230, 230, 230)
botaoPixel.Font = Enum.Font.GothamBold
botaoPixel.TextSize = 11
botaoPixel.AutoButtonColor = false
botaoPixel.Parent = painel

local cantosBtn2 = Instance.new("UICorner")
cantosBtn2.CornerRadius = UDim.new(0, 8)
cantosBtn2.Parent = botaoPixel

local strokeBtn2 = Instance.new("UIStroke")
strokeBtn2.Color = Color3.fromRGB(120, 120, 130)
strokeBtn2.Thickness = 1.2
strokeBtn2.Transparency = 0.35
strokeBtn2.Parent = botaoPixel

-- drag
local arrastando = false
local offset = Vector2.new()
painel.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        arrastando = true
        offset = Vector2.new(input.Position.X - painel.AbsolutePosition.X, input.Position.Y - painel.AbsolutePosition.Y)
    end
end)
UserInputService.InputChanged:Connect(function(input)
    if arrastando and (input.UserInputType == Enum.UserInputType.MouseMovement
    or input.UserInputType == Enum.UserInputType.Touch) then
        painel.Position = UDim2.new(0, input.Position.X - offset.X, 0, input.Position.Y - offset.Y)
    end
end)
UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        arrastando = false
    end
end)

-- ============================================================
-- BACKUP
-- ============================================================
local ativo = false
local pixelAtivo = false
local backup = {}
local processados = {}
local scanThread = nil
local conexaoDescendant = nil

local function salvar(obj, prop)
    if not backup[obj] then backup[obj] = {} end
    if backup[obj][prop] == nil then
        local ok, val = pcall(function() return obj[prop] end)
        if ok then backup[obj][prop] = val end
    end
end

local function aplicar(obj, prop, val)
    salvar(obj, prop)
    pcall(function() obj[prop] = val end)
end

local function restaurarTudo()
    for obj, props in pairs(backup) do
        for prop, val in pairs(props) do
            pcall(function() obj[prop] = val end)
        end
    end
    backup = {}
end

-- ============================================================
-- HEURÍSTICA: LINHA BRANCA
-- ============================================================
local PALAVRAS_LINHA = { "line", "linha", "mark", "court", "boundary", "border", "net" }

local function nomeTemPalavraLinha(nome)
    local lower = string.lower(nome)
    for i = 1, #PALAVRAS_LINHA do
        if string.find(lower, PALAVRAS_LINHA[i], 1, true) then return true end
    end
    return false
end

local function ehBranca(part)
    local c = part.Color
    return c.R > 0.85 and c.G > 0.85 and c.B > 0.85
end

local function ehParteFina(part)
    if not part or not (part:IsA("BasePart") or part:IsA("MeshPart")) then return false end
    local s = part.Size
    return s.Y < 0.5 and (s.X > 2 or s.Z > 2)
end

local function ehLinhaDaQuadra(obj)
    local cls = obj.ClassName
    if cls == "SurfaceGui" then return true end
    if cls == "BasePart" or cls == "MeshPart" then
        if ehParteFina(obj) then return true end
        if ehBranca(obj) and obj.Size.Y < 0.5 then return true end
        if nomeTemPalavraLinha(obj.Name) then return true end
    end
    if cls == "Decal" or cls == "Texture" then
        if nomeTemPalavraLinha(obj.Name) then return true end
        local p = obj.Parent
        if p and (p:IsA("BasePart") or p:IsA("MeshPart")) then
            if ehParteFina(p) or (ehBranca(p) and p.Size.Y < 0.5) then return true end
        end
    end
    return false
end

local function deveIgnorar(obj)
    if obj:IsDescendantOf(Players) then return true end
    if obj:IsDescendantOf(StarterGui) then return true end
    local p = obj.Parent
    while p and p ~= Workspace do
        local cls = p.ClassName
        if cls == "SurfaceGui" or cls == "BillboardGui" or cls == "ScreenGui" then return true end
        if cls == "Humanoid" then return true end
        if cls == "Model" and p:FindFirstChildOfClass("Humanoid") then return true end
        p = p.Parent
    end
    return false
end

-- ============================================================
-- PROCESSAR OBJETO DO MUNDO
-- ============================================================
local function processarObjeto(obj)
    if processados[obj] then return end
    processados[obj] = true
    if deveIgnorar(obj) then return end

    local cls = obj.ClassName

    if cls == "BasePart" or cls == "MeshPart" then
        -- Linha branca: preserva cor, só deixa lisa
        if ehLinhaDaQuadra(obj) then
            if obj.Material ~= Enum.Material.SmoothPlastic then
                salvar(obj, "Material"); obj.Material = Enum.Material.SmoothPlastic
            end
            if obj.Reflectance ~= 0 then
                salvar(obj, "Reflectance"); obj.Reflectance = 0
            end
            if obj.CastShadow then
                salvar(obj, "CastShadow"); obj.CastShadow = false
            end
            return
        end

        -- Chão/parede/estrutura: liso, sem reflexo, cinza sem cor
        if obj.Material ~= Enum.Material.SmoothPlastic then
            salvar(obj, "Material"); obj.Material = Enum.Material.SmoothPlastic
        end
        if obj.Reflectance ~= 0 then
            salvar(obj, "Reflectance"); obj.Reflectance = 0
        end
        if obj.CastShadow then
            salvar(obj, "CastShadow"); obj.CastShadow = false
        end
        if CONFIG.tudoCinza and obj.Color ~= CONFIG.cinza then
            salvar(obj, "Color"); obj.Color = CONFIG.cinza
        end

        -- Mata TextureID de MeshPart
        if cls == "MeshPart" and obj.TextureID ~= "" then
            salvar(obj, "TextureID"); obj.TextureID = ""
        end

    elseif cls == "Texture" or cls == "Decal" then
        if ehLinhaDaQuadra(obj) then return end
        if obj.Transparency < 1 then
            salvar(obj, "Transparency"); obj.Transparency = 1
        end

    elseif cls == "SurfaceAppearance" then
        if CONFIG.removerPBR then
            salvar(obj, "Parent")
            pcall(function() obj.Parent = nil end)
        end

    elseif cls == "SpecialMesh" then
        if obj.TextureId ~= "" then
            salvar(obj, "TextureId"); obj.TextureId = ""
        end

    elseif cls == "ParticleEmitter" or cls == "Trail" or cls == "Beam"
    or cls == "Fire" or cls == "Smoke" or cls == "Sparkles"
    or cls == "Explosion" then
        if obj.Enabled then
            salvar(obj, "Enabled"); obj.Enabled = false
        end

    elseif cls == "PointLight" or cls == "SpotLight" or cls == "SurfaceLight" then
        if CONFIG.desligarLuzes and obj.Enabled then
            salvar(obj, "Enabled"); obj.Enabled = false
        end

    -- Cartas / efeitos no mundo
    elseif cls == "Highlight" or cls == "SelectionBox" or cls == "BillboardGui" then
        if obj.Enabled then
            salvar(obj, "Enabled"); obj.Enabled = false
        end
    end
end

-- ============================================================
-- PROCESSAR UI (efeitos de cartas/brilhos no PlayerGui)
-- ============================================================
local PALAVRAS_CARD = {
    "card", "carta", "rarity", "raridade", "gacha", "pack",
    "pacote", "banner", "spin", "glow", "aura", "sparkle",
    "brilho", "efeito", "effect", "divino", "lendario", "epico",
}

local function nomeTemPalavraCard(nome)
    local lower = string.lower(nome)
    for i = 1, #PALAVRAS_CARD do
        if string.find(lower, PALAVRAS_CARD[i], 1, true) then return true end
    end
    return false
end

local function processarUI()
    if not CONFIG.esconderCards then return end
    local descendants = playerGui:GetDescendants()
    for i = 1, #descendants do
        local obj = descendants[i]
        -- Pula a própria UI do FF
        if not obj:IsDescendantOf(screenGui) then
            local cls = obj.ClassName
            if (cls == "ImageLabel" or cls == "Frame" or cls == "TextLabel")
            and nomeTemPalavraCard(obj.Name) then
                if obj.Visible then
                    salvar(obj, "Visible"); obj.Visible = false
                end
            elseif cls == "UIGradient" or cls == "UIStroke" then
                -- Remove gradientes/brilhos de cartas (não da UI do FF)
                if obj.Parent and nomeTemPalavraCard(obj.Parent.Name) then
                    salvar(obj, "Enabled")
                    pcall(function() obj.Enabled = false end)
                end
            end
        end
    end
end

-- ============================================================
-- LIGHTING
-- ============================================================
local function processarLighting()
    aplicar(Lighting, "GlobalShadows", false)
    aplicar(Lighting, "ShadowSoftness", 0)
    aplicar(Lighting, "FogEnd", 9e9)
    aplicar(Lighting, "FogStart", 0)
    aplicar(Lighting, "Brightness", 1)
    aplicar(Lighting, "EnvironmentDiffuseScale", 0)
    aplicar(Lighting, "EnvironmentSpecularScale", 0)
    aplicar(Lighting, "ExposureCompensation", 0)
    aplicar(Lighting, "Ambient", Color3.fromRGB(150, 150, 150))
    aplicar(Lighting, "OutdoorAmbient", Color3.fromRGB(150, 150, 150))

    local filhos = Lighting:GetChildren()
    for i = 1, #filhos do
        local f = filhos[i]
        local cls = f.ClassName
        if cls == "BlurEffect" or cls == "SunRaysEffect"
        or cls == "ColorCorrectionEffect" or cls == "BloomEffect"
        or cls == "DepthOfFieldEffect" then
            if f.Enabled then salvar(f, "Enabled"); f.Enabled = false end
        elseif cls == "Atmosphere" then
            aplicar(f, "Density", 0); aplicar(f, "Haze", 0); aplicar(f, "Glare", 0)
            if CONFIG.desligarCeu then
                salvar(f, "Parent"); pcall(function() f.Parent = nil end)
            end
        elseif cls == "Clouds" then
            aplicar(f, "Cover", 0); aplicar(f, "Density", 0)
            if CONFIG.desligarCeu then
                salvar(f, "Parent"); pcall(function() f.Parent = nil end)
            end
        elseif cls == "Sky" then
            aplicar(f, "StarCount", 0)
            aplicar(f, "MoonAngularSize", 0)
            aplicar(f, "SunAngularSize", 0)
        end
    end
end

local function processarTerrain()
    local terrain = Workspace:FindFirstChildOfClass("Terrain")
    if not terrain then return end
    aplicar(terrain, "WaterWaveSize", 0)
    aplicar(terrain, "WaterWaveSpeed", 0)
    aplicar(terrain, "WaterReflectance", 0)
    aplicar(terrain, "WaterTransparency", 1)
    aplicar(terrain, "Decoration", false)
end

-- ============================================================
-- SCAN EM LOTES
-- ============================================================
local function scanEmLotes()
    scanThread = task.spawn(function()
        local todos = Workspace:GetDescendants()
        local total = #todos
        local i = 1
        while i <= total and ativo do
            local fim = math.min(i + CONFIG.lote - 1, total)
            for j = i, fim do
                if not ativo then break end
                processarObjeto(todos[j])
            end
            i = fim + 1
            if ativo and i <= total then
                task.wait(CONFIG.pausaLote + math.random() * CONFIG.jitter)
            end
        end
        if ativo then processarUI() end
    end)
end

-- ============================================================
-- DESCENDANTADDED
-- ============================================================
local function conectarDescendantAdded()
    conexaoDescendant = Workspace.DescendantAdded:Connect(function(obj)
        if not ativo then return end
        task.defer(function()
            if ativo then processarObjeto(obj) end
        end)
    end)
end

local function desconectarDescendantAdded()
    if conexaoDescendant then
        pcall(function() conexaoDescendant:Disconnect() end)
        conexaoDescendant = nil
    end
end

-- ============================================================
-- TOGGLE
-- ============================================================
local function ativar()
    if ativo then return end
    ativo = true
    processarLighting()
    processarTerrain()
    scanEmLotes()
    conectarDescendantAdded()
    botao.Text = "ON"
    TweenService:Create(botao, TweenInfo.new(0.15), { BackgroundColor3 = Color3.fromRGB(120, 40, 180) }):Play()
    TweenService:Create(strokeBtn, TweenInfo.new(0.15), { Color = Color3.fromRGB(180, 120, 255), Transparency = 0 }):Play()
end

local function desativar()
    if not ativo then return end
    ativo = false
    if scanThread then
        pcall(function() task.cancel(scanThread) end)
        scanThread = nil
    end
    desconectarDescendantAdded()
    restaurarTudo()
    processados = {}
    botao.Text = "OFF"
    TweenService:Create(botao, TweenInfo.new(0.15), { BackgroundColor3 = Color3.fromRGB(55, 55, 65) }):Play()
    TweenService:Create(strokeBtn, TweenInfo.new(0.15), { Color = Color3.fromRGB(120, 120, 130), Transparency = 0.35 }):Play()
end

local function ativarPixel()
    if pixelAtivo then return end
    pixelAtivo = true
    aplicarFastFlagsTextura()
    pcall(function() settings().Rendering.QualityLevel = Enum.QualityLevel.Level01 end)
    botaoPixel.Text = "PX ON"
    TweenService:Create(botaoPixel, TweenInfo.new(0.15), { BackgroundColor3 = Color3.fromRGB(120, 40, 180) }):Play()
    TweenService:Create(strokeBtn2, TweenInfo.new(0.15), { Color = Color3.fromRGB(180, 120, 255), Transparency = 0 }):Play()
end

local function desativarPixel()
    if not pixelAtivo then return end
    pixelAtivo = false
    reverterFastFlagsTextura()
    botaoPixel.Text = "PX"
    TweenService:Create(botaoPixel, TweenInfo.new(0.15), { BackgroundColor3 = Color3.fromRGB(55, 55, 65) }):Play()
    TweenService:Create(strokeBtn2, TweenInfo.new(0.15), { Color = Color3.fromRGB(120, 120, 130), Transparency = 0.35 }):Play()
end

botao.MouseButton1Click:Connect(function()
    if ativo then desativar() else ativar() end
end)

botaoPixel.MouseButton1Click:Connect(function()
    if pixelAtivo then desativarPixel() else ativarPixel() end
end)
