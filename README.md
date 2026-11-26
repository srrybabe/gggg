--[[
    AvatarHub (roda no CLIENTE / executor)

    Aba exclusiva do Ro-vibes (só aparece nesse jogo): ao morrer espera o
    respawn -> equipa o Tool -> escreve o nick na caixa de texto do item ->
    clica no botão "Copy".
    O script acha a TextBox e o botão pelo tipo/texto; se o jogo usar outros
    nomes, ajuste o CONFIG.

    Ordem do arquivo:
      1. CONFIG
      2. Serviços e estado
      3. Núcleo (log, conexões, matar script, jogo, donos)
      4. Recursos: copiar avatar, movimento, proteção, servidores
      5. Arquivos (favoritos e tecla do menu)
      6. UI (tema e helpers), tags e presença
      7. buildMenu: janela > páginas (Início, Rovibes, Stalk, Movement,
         Servidores, Configurações) > navegação/busca > janela
]]

----------------------------------------------------------------
-- CONFIG
----------------------------------------------------------------
local CONFIG = {
    -- Auto avatar (Ro-vibes)
    TOOL_NAME         = "Controller", -- nome do item (Tool) na mochila
    TARGET_NICK       = "auv1u",      -- nickname a ser escrito
    BUTTON_TEXT       = "Copy",       -- texto do botão de confirmar
    DELAY_AFTER_EQUIP = 0.6,          -- tempo p/ a GUI do item abrir
    TIMEOUT           = 8,            -- tempo máx. esperando o item/GUI
    RETRY_EVERY       = 1.5,          -- intervalo entre tentativas de "clicar" no item
    USE_SCREEN_CLICK  = true,         -- clique de mouse na tela depois de equipar
    RE_COMMAND        = "/re",        -- comando de respawn do jogo
    AUTO_SKIN_RE      = true,         -- recoloca a skin depois de um /re

    -- Proteção (Ro-vibes)
    ANTI_FLING         = false,       -- bloqueia fling
    ANTI_FLING_MAX_VEL = 250,         -- velocidade acima disso é zerada
    ANTI_CUFF          = false,       -- dá /re sozinho quando algemado
    CUFF_KEYWORDS = { "cuff", "algema", "shackle" },       -- nomes de objetos/atributos que indicam algema
    CUFF_IGNORE   = { "load", "done", "ready", "cooldown" }, -- nomes com essas palavras são ignorados

    -- Movimento
    CLICK_TP      = false,            -- Click TP ligado/desligado
    CLICK_TP_CTRL = true,             -- exigir CTRL para teleportar
    TP_HEIGHT     = 3,                -- altura acima do ponto clicado
    ANTI_AFK      = false,            -- evita kick por ficar parado
    WALKSPEED_ON  = false,            -- Walk Speed ligado/desligado
    WALKSPEED     = 16,               -- velocidade escolhida
    WALKSPEED_MIN = 1,
    WALKSPEED_MAX = 200,

    -- Stalk
    STICK_DISTANCE = 3,               -- distância atrás do jogador ao "grudar"
    HEADSIT_HEIGHT = 1.8,             -- altura acima da cabeça ao sentar

    -- Servidores
    SERVER_PAGES = 5,                 -- páginas (100 servidores cada) na lista de servidores

    -- Tags e presença
    SHOW_TAGS      = true,            -- mostra as tags acima da cabeça
    SHARE_PRESENCE = true,            -- avisa os outros usuários do script que você está usando
    PRESENCE_URL   = "",              -- Firebase Realtime Database (ou similar) que compartilha as tags
    OWNER_TAG   = "OWNER",            -- tag dos donos
    USER_TAG    = "USER",             -- tag de quem não é dono
    OWNER_NAMES = { "fether99" },     -- donos pelo nome (resolvido ao iniciar)
    OWNER_IDS   = {},                 -- donos pelo UserId (mais seguro): { [123456789] = true }

    -- Jogo e menu
    GAME_TAB_NAME     = "Rovibes",    -- nome da aba exclusiva do jogo
    ROVIBES_PLACE_IDS = { 6808306281 }, -- PlaceId/UniverseId do Ro-vibes (o nome muda conforme o idioma da conta)
    FORCE_ROVIBES     = false,        -- força o modo Rovibes se a detecção falhar
    MENU_KEY          = "RightShift", -- tecla que mostra/esconde o menu
}

----------------------------------------------------------------
-- SERVIÇOS / ESTADO
----------------------------------------------------------------
local Players            = game:GetService("Players")
local UserInputService   = game:GetService("UserInputService")
local RunService         = game:GetService("RunService")
local HttpService        = game:GetService("HttpService")
local MarketplaceService = game:GetService("MarketplaceService")
local TeleportService    = game:GetService("TeleportService")
local Stats              = game:GetService("Stats")
local TextChatService    = game:GetService("TextChatService")
local ReplicatedStorage  = game:GetService("ReplicatedStorage")
local player             = Players.LocalPlayer

local autoEnabled = true -- rodar automaticamente ao morrer
local running     = false
local alive       = true -- vira false quando o script é morto
local menuGui            -- ScreenGui do menu (pra ignorar na busca da GUI do jogo)
local statusHook         -- recebe as mensagens de print/warn
local conns, killHooks = {}, {} -- conexões globais e rotinas de limpeza
local isRovibes = false  -- true quando o jogo atual é o Ro-vibes
local gameInfo = { name = nil, ready = false }
local onGameReady        -- o menu define: reage à detecção do jogo
local protectHook        -- o menu define: mostra os avisos de proteção

local _print, _warn = print, warn
local function print(msg) _print(msg); if statusHook then statusHook(msg, false) end end
local function warn(msg)  _warn(msg);  if statusHook then statusHook(msg, true)  end end

local function protectLog(msg, bad)
    _print("[Proteção] " .. msg)
    if protectHook then protectHook(msg, bad) end
end

-- conecta um evento global guardando a conexão (para o "Matar script" desligar tudo)
local function on(signal, fn)
    local c = signal:Connect(fn)
    table.insert(conns, c)
    return c
end

local function killScript()
    if not alive then return end
    alive = false
    for _, f in ipairs(killHooks) do pcall(f) end
    for _, c in ipairs(conns) do pcall(function() c:Disconnect() end) end
    table.clear(conns)
    autoEnabled, running, statusHook = false, false, nil
    if menuGui then pcall(function() menuGui:Destroy() end) end
    menuGui = nil
    _print("[AvatarHub] Script encerrado.")
end

-- executar de novo mata a instância anterior (evita conexões duplicadas)
local env = (typeof(getgenv) == "function" and getgenv()) or _G
if typeof(env.__AvatarHubKill) == "function" then pcall(env.__AvatarHubKill) end
env.__AvatarHubKill = killScript

-- donos (tag OWNER): só quem está em OWNER_IDS / OWNER_NAMES
local ownerNames = {} -- plano B: nomes que não deu para resolver em UserId (ex: limite de requisições)
for _, name in ipairs(CONFIG.OWNER_NAMES) do
    local ok, id = pcall(function() return Players:GetUserIdFromNameAsync(name) end)
    if ok and id then CONFIG.OWNER_IDS[id] = true else ownerNames[name:lower()] = true end
end
local function isOwner(userId)
    if CONFIG.OWNER_IDS[userId] == true then return true end
    local p = Players:GetPlayerByUserId(userId)
    return p ~= nil and ownerNames[p.Name:lower()] == true
end

-- detecta se o jogo atual é o Ro-vibes (nome, PlaceId ou GameId do CONFIG)
-- o nome do jogo muda conforme o idioma da conta (ex: "Ro-vibrações"), então basta começar com "rovib"
local function isRovibesName(n)
    n = (n or ""):lower():gsub("[^%w]", "")
    return n:find("rovib", 1, true) ~= nil or n:find("robibes", 1, true) ~= nil
end

local gameDetected = false
local function recomputeGame()
    isRovibes = CONFIG.FORCE_ROVIBES or gameDetected
    if alive and onGameReady then onGameReady() end
end

local function detectGame()
    for _ = 1, 3 do
        local ok, info = pcall(function() return MarketplaceService:GetProductInfo(game.PlaceId) end)
        if ok and info and info.Name then gameInfo.name = info.Name break end
        task.wait(1)
    end
    local byId = false
    for _, id in ipairs(CONFIG.ROVIBES_PLACE_IDS) do
        if id == game.PlaceId or id == game.GameId then byId = true end
    end
    gameDetected = byId or isRovibesName(gameInfo.name) or isRovibesName(game.Name)
    gameInfo.ready = true
    recomputeGame()
end
task.spawn(detectGame)

local function char() return player.Character end
local function root(c) return c and c:FindFirstChild("HumanoidRootPart") end
local function humanoid(c) return c and c:FindFirstChildOfClass("Humanoid") end

----------------------------------------------------------------
-- COPIAR AVATAR
----------------------------------------------------------------
local function usernameExists(name)
    local ok, id = pcall(function() return Players:GetUserIdFromNameAsync(name) end)
    return ok and id ~= nil, id
end

local function waitForTool(name)
    local deadline = os.clock() + CONFIG.TIMEOUT
    while os.clock() < deadline and alive do
        local tool = (char() and char():FindFirstChild(name)) or player.Backpack:FindFirstChild(name)
        if tool and tool:IsA("Tool") then return tool end
        task.wait(0.2)
    end
end

local function equipTool(tool)
    local hum = humanoid(char())
    if not hum then return end
    if tool.Parent ~= char() then hum:EquipTool(tool) end
end

-- "clica" com o item na mão (evento Tool.Activated)
local function activateTool(tool)
    pcall(function() tool:Activate() end)
    if typeof(getconnections) == "function" then
        pcall(function()
            for _, c in ipairs(getconnections(tool.Activated)) do pcall(function() c:Fire() end) end
        end)
    end
end

-- clique real no meio da tela (jogos que ouvem o mouse em vez de Tool.Activated)
local function clickScreen()
    if typeof(mouse1click) == "function" then pcall(mouse1click) end
    pcall(function()
        local vim = game:GetService("VirtualInputManager")
        local vp  = workspace.CurrentCamera.ViewportSize
        local x, y = vp.X / 2, vp.Y / 2
        vim:SendMouseMoveEvent(x, y, game)
        vim:SendMouseButtonEvent(x, y, 0, true, game, 1)
        task.wait(0.05)
        vim:SendMouseButtonEvent(x, y, 0, false, game, 1)
    end)
end

local function isMine(obj) return menuGui ~= nil and obj:IsDescendantOf(menuGui) end

-- true se o objeto e todos os ancestrais estão visíveis
local function fullyVisible(obj, gui)
    local p = obj
    while p and p ~= gui do
        if p:IsA("GuiObject") and not p.Visible then return false end
        if p:IsA("ScreenGui") and not p.Enabled then return false end
        p = p.Parent
    end
    return true
end

local function findTextBox()
    local gui = player:FindFirstChildOfClass("PlayerGui")
    if not gui then return end
    for _, d in ipairs(gui:GetDescendants()) do
        if d:IsA("TextBox") and not isMine(d) and fullyVisible(d, gui) then return d end
    end
end

-- acha o botão pelo texto (o próprio botão ou um label dentro dele)
local function findButton(text)
    local gui = player:FindFirstChildOfClass("PlayerGui")
    if not gui then return end
    for _, d in ipairs(gui:GetDescendants()) do
        if (d:IsA("TextButton") or d:IsA("TextLabel")) and d.Visible and not isMine(d)
            and d.Text:gsub("%s+", ""):lower() == text:lower() then
            local node = d
            while node and node ~= gui do
                if node:IsA("GuiButton") then return node end
                node = node.Parent
            end
        end
    end
end

local function clickButton(btn)
    if typeof(getconnections) == "function" then
        for _, ev in ipairs({ "MouseButton1Click", "Activated", "MouseButton1Down", "MouseButton1Up" }) do
            for _, c in ipairs(getconnections(btn[ev])) do pcall(function() c:Fire() end) end
        end
    elseif typeof(firesignal) == "function" then
        pcall(firesignal, btn.MouseButton1Click)
        pcall(firesignal, btn.Activated)
    else
        local vim = game:GetService("VirtualInputManager")
        local pos, size = btn.AbsolutePosition, btn.AbsoluteSize
        local x, y = pos.X + size.X / 2, pos.Y + size.Y / 2 + 36 -- 36 = topbar
        vim:SendMouseButtonEvent(x, y, 0, true, game, 0)
        vim:SendMouseButtonEvent(x, y, 0, false, game, 0)
    end
end

local function doRoutine()
    if running or not alive then return end
    running = true

    local function stop(msg)
        warn("[AutoCopy] " .. msg)
        running = false
    end

    local exists, userId = usernameExists(CONFIG.TARGET_NICK)
    if not exists then return stop(("Usuário '%s' NÃO existe."):format(CONFIG.TARGET_NICK)) end
    print(("[AutoCopy] Usuário confirmado: %s (UserId %d)"):format(CONFIG.TARGET_NICK, userId))

    local tool = waitForTool(CONFIG.TOOL_NAME)
    if not tool then return stop("Item '" .. CONFIG.TOOL_NAME .. "' não encontrado.") end
    equipTool(tool)
    task.wait(CONFIG.DELAY_AFTER_EQUIP)

    -- ativa o item até a caixa de texto aparecer
    local box
    local deadline, lastActivate = os.clock() + CONFIG.TIMEOUT, 0
    while not box and os.clock() < deadline and alive do
        if os.clock() - lastActivate >= CONFIG.RETRY_EVERY then
            if tool.Parent ~= char() then equipTool(tool); task.wait(0.2) end
            activateTool(tool)
            if CONFIG.USE_SCREEN_CLICK then clickScreen() end
            lastActivate = os.clock()
        end
        task.wait(0.2)
        box = findTextBox()
    end
    if not box then return stop("Caixa de texto não encontrada.") end

    box:CaptureFocus()
    box.Text = CONFIG.TARGET_NICK
    task.wait(0.1)
    box:ReleaseFocus()

    if box.Text ~= CONFIG.TARGET_NICK then return stop("O texto não foi preenchido corretamente.") end
    local btn = findButton(CONFIG.BUTTON_TEXT)
    if not btn then return stop("Botão '" .. CONFIG.BUTTON_TEXT .. "' não encontrado.") end

    clickButton(btn)
    print("[AutoCopy] Avatar copiado de " .. CONFIG.TARGET_NICK)
    running = false
end

-- só roda no Ro-vibes (as funções ficam na aba exclusiva do jogo)
local function canAuto() return alive and autoEnabled and isRovibes end

-- pede para recolocar a skin quando o personagem renascer (morte ou /re)
local pendingAt
local function markPendingSkin() pendingAt = os.clock() end

local function onCharacter(c)
    local hum = c:WaitForChild("Humanoid", 10)
    if not hum or not alive then return end
    on(hum.Died, function()
        if not canAuto() then return end
        print("[AutoCopy] Você morreu. Aguardando respawn...")
        markPendingSkin()
    end)
    if pendingAt and os.clock() - pendingAt < 40 then
        pendingAt = nil
        task.wait(1)
        if alive and isRovibes then doRoutine() end
    end
end
if player.Character then task.spawn(onCharacter, player.Character) end
on(player.CharacterAdded, onCharacter)

-- manda um comando no chat (TextChatService ou chat antigo)
local function sendChat(msg)
    local ok = false
    if TextChatService.ChatVersion == Enum.ChatVersion.TextChatService then
        local channels = TextChatService:FindFirstChild("TextChannels")
        local general = channels and channels:FindFirstChild("RBXGeneral")
        if general then ok = pcall(function() general:SendAsync(msg) end) end
    else
        local events = ReplicatedStorage:FindFirstChild("DefaultChatSystemChatEvents")
        local say = events and events:FindFirstChild("SayMessageRequest")
        if say then ok = pcall(function() say:FireServer(msg, "All") end) end
    end
    return ok
end

-- envia o /re e recoloca a skin quando renascer
local function requestRe()
    if CONFIG.AUTO_SKIN_RE and isRovibes then markPendingSkin() end
    return sendChat(CONFIG.RE_COMMAND)
end

-- /re digitado por você também recoloca a skin
local function onChatText(text)
    local t = tostring(text):lower():gsub("^%s+", ""):gsub("%s+$", "")
    if t == CONFIG.RE_COMMAND:lower() and CONFIG.AUTO_SKIN_RE and isRovibes then markPendingSkin() end
end
on(player.Chatted, onChatText)
pcall(function() on(TextChatService.SendingMessage, function(m) onChatText(m.Text) end) end)

----------------------------------------------------------------
-- MOVEMENT: CLICK TP + ANTI AFK
----------------------------------------------------------------
on(UserInputService.InputBegan, function(input, processed)
    if processed or not CONFIG.CLICK_TP then return end
    if input.UserInputType ~= Enum.UserInputType.MouseButton1 then return end
    if CONFIG.CLICK_TP_CTRL and not (UserInputService:IsKeyDown(Enum.KeyCode.LeftControl)
        or UserInputService:IsKeyDown(Enum.KeyCode.RightControl)) then return end

    local hrp, cam = root(char()), workspace.CurrentCamera
    if not (hrp and cam) then return end
    local loc = UserInputService:GetMouseLocation()
    local ray = cam:ViewportPointToRay(loc.X, loc.Y)
    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.FilterDescendantsInstances = { char() }
    local hit = workspace:Raycast(ray.Origin, ray.Direction * 2000, params)
    if hit then
        local rotation = hrp.CFrame - hrp.CFrame.Position -- mantém para onde você olha
        hrp.CFrame = CFrame.new(hit.Position + Vector3.new(0, CONFIG.TP_HEIGHT, 0)) * rotation
    end
end)

on(player.Idled, function()
    if not CONFIG.ANTI_AFK then return end
    pcall(function()
        local vu = game:GetService("VirtualUser")
        vu:CaptureController()
        vu:ClickButton2(Vector2.new())
    end)
end)

----------------------------------------------------------------
-- MOVEMENT: WALK SPEED
----------------------------------------------------------------
local defaultWalkSpeed
on(RunService.Heartbeat, function()
    local hum = humanoid(char())
    if not hum then return end
    if CONFIG.WALKSPEED_ON then
        if defaultWalkSpeed == nil then defaultWalkSpeed = hum.WalkSpeed end
        if hum.WalkSpeed ~= CONFIG.WALKSPEED then hum.WalkSpeed = CONFIG.WALKSPEED end
    elseif defaultWalkSpeed then
        hum.WalkSpeed = defaultWalkSpeed
        defaultWalkSpeed = nil
    end
end)

----------------------------------------------------------------
-- PROTEÇÃO (Ro-vibes): anti fling + anti algema
----------------------------------------------------------------
-- anti fling: sem colisão com os outros jogadores + velocidade absurda é zerada
local origCollide = setmetatable({}, { __mode = "k" })
local othersParts, lastScan = {}, 0

local function restoreCollide()
    for part, v in pairs(origCollide) do
        pcall(function() part.CanCollide = v end)
        origCollide[part] = nil
    end
end

local function scanOthers()
    othersParts = {}
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= player and p.Character then
            for _, d in ipairs(p.Character:GetDescendants()) do
                if d:IsA("BasePart") then table.insert(othersParts, d) end
            end
        end
    end
end

on(RunService.Stepped, function()
    if not (CONFIG.ANTI_FLING and isRovibes) then
        if next(origCollide) then restoreCollide() end
        return
    end
    if os.clock() - lastScan > 1 then
        lastScan = os.clock()
        scanOthers()
    end
    for i = 1, #othersParts do
        local part = othersParts[i]
        if part.Parent then
            if origCollide[part] == nil then origCollide[part] = part.CanCollide end
            part.CanCollide = false
        end
    end
end)

local lastFlingLog = 0
on(RunService.Heartbeat, function()
    if not (CONFIG.ANTI_FLING and isRovibes) then return end
    local hrp = root(char())
    if not hrp then return end
    if hrp.AssemblyLinearVelocity.Magnitude > CONFIG.ANTI_FLING_MAX_VEL
        or hrp.AssemblyAngularVelocity.Magnitude > 100 then
        hrp.AssemblyLinearVelocity = Vector3.zero
        hrp.AssemblyAngularVelocity = Vector3.zero
        if os.clock() - lastFlingLog > 2 then
            lastFlingLog = os.clock()
            protectLog("Fling bloqueado (velocidade zerada)", false)
        end
    end
end)

-- anti algema: procura objetos/atributos de algema no seu personagem e dá /re
local function hasWord(name, list)
    name = name:lower()
    for _, k in ipairs(list) do
        if k ~= "" and name:find(k, 1, true) then return true end
    end
    return false
end

local function isCuffName(n)
    return hasWord(n, CONFIG.CUFF_KEYWORDS) and not hasWord(n, CONFIG.CUFF_IGNORE)
end

local function truthy(v)
    if typeof(v) == "boolean" then return v end
    if typeof(v) == "number" then return v ~= 0 end
    if typeof(v) == "string" then
        local l = v:lower()
        return l ~= "" and l ~= "false" and l ~= "0"
    end
    return v ~= nil
end

-- o que já existia na "calibragem" (sem algema) nunca conta como algema
local cuffBaseline = {}

-- lista tudo que parece algema agora no seu personagem (objetos e atributos)
local function cuffMatches()
    local found = {}
    local c = char()
    if not c then return found end
    local function add(key, text)
        if not cuffBaseline[key] then table.insert(found, { key = key, text = text }) end
    end

    local holders = { c, player }
    local hum = humanoid(c)
    if hum then table.insert(holders, hum) end
    for _, h in ipairs(holders) do
        for name, v in pairs(h:GetAttributes()) do
            if isCuffName(name) and truthy(v) then
                add("attr:" .. name .. "=" .. tostring(v), "atributo " .. name)
            end
        end
    end
    for _, d in ipairs(c:GetDescendants()) do
        if isCuffName(d.Name) and not d:IsA("Tool") and not d:IsA("Accessory")
            and not d:FindFirstAncestorWhichIsA("Tool") and not d:FindFirstAncestorWhichIsA("Accessory")
            and (not d:IsA("ValueBase") or truthy(d.Value)) then
            add("obj:" .. d.Name, d.Name)
        end
    end
    return found
end

local function cuffReason()
    local m = cuffMatches()
    return m[1] and m[1].text
end

-- guarda o estado atual (sem algema) como "normal"
local function calibrateCuff()
    cuffBaseline = {}
    local n = 0
    for _, m in ipairs(cuffMatches()) do
        cuffBaseline[m.key] = true
        n += 1
    end
    return n
end

local lastCuffRe = 0
task.spawn(function()
    while alive do
        task.wait(0.4)
        if CONFIG.ANTI_CUFF and isRovibes and os.clock() - lastCuffRe > 8 then
            local why = cuffReason()
            if why then
                lastCuffRe = os.clock()
                protectLog("Algemado (" .. why .. "): enviando " .. CONFIG.RE_COMMAND, false)
                if not requestRe() then protectLog("Não consegui enviar o comando no chat", true) end
            end
        end
    end
end)

table.insert(killHooks, function()
    restoreCollide()
    local hum = humanoid(char())
    if hum and defaultWalkSpeed then hum.WalkSpeed = defaultWalkSpeed end
end)

----------------------------------------------------------------
-- SERVIDORES
----------------------------------------------------------------
-- função de request do executor (varia entre executores)
local function requestFn()
    local req = (typeof(syn) == "table" and syn.request) or http_request or request
        or (typeof(http) == "table" and http.request)
    if typeof(req) == "function" then return req end
end

local function httpGet(url)
    local req = requestFn()
    if req then
        local ok, r = pcall(req, { Url = url, Method = "GET" })
        if ok and r and r.Body then return r.Body end
    end
    local ok, body = pcall(function() return game:HttpGet(url) end)
    if ok then return body end
end

-- entra de novo no mesmo servidor (ou num novo, se estiver sozinho)
local function rejoinServer()
    pcall(function()
        if #Players:GetPlayers() <= 1 then
            TeleportService:Teleport(game.PlaceId, player)
        else
            TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, player)
        end
    end)
end

local function joinServer(jobId)
    pcall(function() TeleportService:TeleportToPlaceInstance(game.PlaceId, jobId, player) end)
end

----------------------------------------------------------------
-- ARQUIVOS (favoritos + tecla do menu, se o executor tiver writefile)
----------------------------------------------------------------
local FAV_FILE, SETTINGS_FILE = "AvatarHub_favoritos.json", "AvatarHub_config.json"
local favorites = {}
local canRead = typeof(isfile) == "function" and typeof(readfile) == "function"

local function readJson(file)
    if not canRead then return end
    local ok, data = pcall(function()
        if isfile(file) then return HttpService:JSONDecode(readfile(file)) end
    end)
    if ok and typeof(data) == "table" then return data end
end

local function writeJson(file, data)
    if typeof(writefile) == "function" then
        pcall(function() writefile(file, HttpService:JSONEncode(data)) end)
    end
end

for _, n in ipairs(readJson(FAV_FILE) or {}) do
    if typeof(n) == "string" then table.insert(favorites, n) end
end
do
    local cfg = readJson(SETTINGS_FILE)
    if cfg and typeof(cfg.MENU_KEY) == "string" and Enum.KeyCode[cfg.MENU_KEY] then
        CONFIG.MENU_KEY = cfg.MENU_KEY
    end
end

local function saveFavorites() writeJson(FAV_FILE, favorites) end
local function saveSettings()  writeJson(SETTINGS_FILE, { MENU_KEY = CONFIG.MENU_KEY }) end

local function hasFavorite(name)
    for i, n in ipairs(favorites) do
        if n:lower() == name:lower() then return i end
    end
end

----------------------------------------------------------------
-- UI: tema e helpers
----------------------------------------------------------------
local C = {
    bg        = Color3.fromRGB(9, 5, 6),
    side      = Color3.fromRGB(13, 7, 8),
    panel     = Color3.fromRGB(22, 11, 13),
    panel2    = Color3.fromRGB(42, 15, 19),
    line      = Color3.fromRGB(82, 22, 28),
    accent    = Color3.fromRGB(220, 38, 38),
    accentDim = Color3.fromRGB(122, 20, 28),
    text      = Color3.fromRGB(255, 244, 244),
    muted     = Color3.fromRGB(180, 142, 144),
    ok        = Color3.fromRGB(110, 231, 183),
    bad       = Color3.fromRGB(255, 120, 120),
    warn      = Color3.fromRGB(250, 204, 21),
    blood     = Color3.fromRGB(165, 12, 24),
    bloodDark = Color3.fromRGB(112, 6, 16),
}
local FONT, FONTB = Enum.Font.GothamMedium, Enum.Font.GothamBold
local LEFT, CENTER, RIGHT = Enum.TextXAlignment.Left, Enum.TextXAlignment.Center, Enum.TextXAlignment.Right

local function new(class, props, parent)
    local o = Instance.new(class)
    for k, v in pairs(props) do o[k] = v end
    o.Parent = parent
    return o
end

local function round(o, r)
    return new("UICorner", { CornerRadius = UDim.new(0, r or 10) }, o)
end

local function stroke(o, col, th)
    return new("UIStroke", { Color = col or C.line, Thickness = th or 1,
        ApplyStrokeMode = Enum.ApplyStrokeMode.Border }, o)
end

local function label(parent, text, size, color, font, pos, sz, align)
    return new("TextLabel", {
        BackgroundTransparency = 1, Text = text, TextSize = size,
        TextColor3 = color or C.text, Font = font or FONT,
        Position = pos or UDim2.new(), Size = sz or UDim2.new(1, 0, 0, size + 4),
        TextXAlignment = align or LEFT, TextTruncate = Enum.TextTruncate.AtEnd,
    }, parent)
end

local function button(parent, text, color, size, pos, textSize, radius)
    local b = new("TextButton", {
        Text = text, TextColor3 = C.text, Font = FONTB, TextSize = textSize or 12,
        BackgroundColor3 = color, Size = size, Position = pos or UDim2.new(),
        AutoButtonColor = true, BorderSizePixel = 0,
    }, parent)
    round(b, radius or 8)
    return b
end

-- botãozinho alinhado à direita de uma linha (x negativo = distância da borda direita)
local function miniButton(parent, text, x, w, color)
    return button(parent, text, color, UDim2.new(0, w, 0, 24), UDim2.new(1, x, 0.5, -12), 11, 6)
end

local function textBox(parent, text, size, pos, textSize)
    local tb = new("TextBox", {
        Size = size, Position = pos, BackgroundColor3 = C.bg, Text = text,
        TextColor3 = C.text, PlaceholderColor3 = C.muted, Font = FONT, TextSize = textSize or 12,
        TextXAlignment = LEFT, ClearTextOnFocus = false, BorderSizePixel = 0,
    }, parent)
    round(tb, 8); stroke(tb)
    return tb
end

local function isPointer(input)
    return input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch
end

local layoutN = 0
local function ordered(o)
    layoutN += 1
    o.LayoutOrder = layoutN
    return o
end

local thumbs = {}
local function loadThumb(img, userId)
    if thumbs[userId] then img.Image = thumbs[userId] return end
    task.spawn(function()
        local ok, content = pcall(function()
            return Players:GetUserThumbnailAsync(userId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size48x48)
        end)
        if ok then
            thumbs[userId] = content
            if img.Parent then img.Image = content end
        end
    end)
end

-- tag de rank (OWNER só para quem está na lista de donos)
local function rankTag(parent, pos, userId)
    local owner = isOwner(userId or player.UserId)
    local t = new("TextLabel", {
        Size = UDim2.new(0, 46, 0, 14), Position = pos or UDim2.new(),
        BackgroundColor3 = owner and C.blood or C.panel2,
        Text = owner and CONFIG.OWNER_TAG or CONFIG.USER_TAG, TextColor3 = C.text,
        Font = FONTB, TextSize = 8, BorderSizePixel = 0,
    }, parent)
    round(t, 4); stroke(t, owner and C.accent or C.line)
    return t
end

----------------------------------------------------------------
-- TAGS ACIMA DA CABEÇA + PRESENÇA (quem usa o script neste servidor)
----------------------------------------------------------------
local function detectPlatform()
    local ok, plat = pcall(function() return UserInputService:GetPlatform() end)
    if ok and plat then
        local n = plat.Name
        if n == "IOS" or n == "Android" then return "mobile" end
        if n:find("XBox") or n:find("PS") or n == "NX" or n == "WiiU" or n == "AndroidTV" then return "console" end
        return "pc"
    end
    if UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled then return "mobile" end
    if UserInputService.GamepadEnabled and not UserInputService.KeyboardEnabled then return "console" end
    return "pc"
end
local myPlatform = detectPlatform()

-- ícone de PC / celular / controle desenhado com frames (24x20)
local function platformIcon(parent, kind)
    local white = Color3.fromRGB(235, 235, 245)
    local box = new("Frame", { Size = UDim2.new(0, 24, 0, 20), BackgroundTransparency = 1, LayoutOrder = 1 }, parent)
    local function piece(w, h, x, y, radius, filled)
        local f = new("Frame", { Size = UDim2.new(0, w, 0, h), Position = UDim2.new(0, x, 0, y), BorderSizePixel = 0,
            BackgroundColor3 = filled and white or Color3.fromRGB(20, 18, 28) }, box)
        if radius then round(f, radius) end
        if not filled then new("UIStroke", { Color = white, Thickness = 1.6 }, f) end
        return f
    end
    if kind == "mobile" then
        piece(11, 18, 6, 1, 3, false)  -- celular
        piece(5, 1, 9, 15, nil, true)  -- barra inferior
    elseif kind == "console" then
        piece(22, 12, 1, 4, 6, false)  -- controle
        piece(3, 3, 6, 8, 2, true)
        piece(3, 3, 15, 8, 2, true)
    else
        piece(22, 14, 1, 0, 2, false)  -- tela
        piece(4, 3, 10, 14, nil, true) -- pé
        piece(12, 2, 6, 17, 1, true)   -- base
    end
    return box
end

local function buildTag(head, userId, platform)
    local owner = isOwner(userId)
    local gui = new("BillboardGui", { Name = "KaosTag", Adornee = head, Size = UDim2.new(0, 170, 0, 40),
        StudsOffsetWorldSpace = Vector3.new(0, 3.3, 0), MaxDistance = 120, LightInfluence = 0, Active = false }, head)
    gui:SetAttribute("sig", (owner and "o" or "u") .. platform)

    local row = new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 1, 0) }, gui)
    new("UIListLayout", { FillDirection = Enum.FillDirection.Horizontal, Padding = UDim.new(0, 6),
        HorizontalAlignment = Enum.HorizontalAlignment.Center, VerticalAlignment = Enum.VerticalAlignment.Center,
        SortOrder = Enum.SortOrder.LayoutOrder }, row)
    platformIcon(row, platform)

    local col = new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(0, 0, 0, 34),
        AutomaticSize = Enum.AutomaticSize.X, LayoutOrder = 2 }, row)
    new("UIListLayout", { SortOrder = Enum.SortOrder.LayoutOrder }, col)
    local function text(str, size, color, order, font)
        local l = new("TextLabel", { BackgroundTransparency = 1, Size = UDim2.new(0, 0, 0, size + 3),
            AutomaticSize = Enum.AutomaticSize.X, Text = str, TextSize = size, TextColor3 = color,
            Font = font, LayoutOrder = order }, col)
        new("UIStroke", { Color = Color3.new(0, 0, 0), Thickness = 1.5 }, l)
    end
    text(owner and CONFIG.OWNER_TAG or CONFIG.USER_TAG, 18,
        owner and Color3.fromRGB(255, 70, 70) or Color3.fromRGB(215, 215, 225), 1, Enum.Font.GothamBlack)
    text("KAOS", 11, Color3.fromRGB(190, 190, 200), 2, Enum.Font.GothamBold)
end

local tagUsers = {} -- userId -> plataforma (quem usa o script neste servidor)
local function headOf(p) return p.Character and p.Character:FindFirstChild("Head") end

local function syncTags()
    local want = {}
    if CONFIG.SHOW_TAGS then
        want[player.UserId] = myPlatform
        for id, plat in pairs(tagUsers) do want[id] = plat end
    end
    for _, p in ipairs(Players:GetPlayers()) do
        local head = headOf(p)
        if head then
            local plat = want[p.UserId]
            local tag = head:FindFirstChild("KaosTag")
            if plat then
                local sig = (isOwner(p.UserId) and "o" or "u") .. plat
                if not tag or tag:GetAttribute("sig") ~= sig then
                    if tag then tag:Destroy() end
                    buildTag(head, p.UserId, plat)
                end
            elseif tag then
                tag:Destroy()
            end
        end
    end
end

task.spawn(function()
    while alive do
        pcall(syncTags)
        task.wait(1)
    end
end)

-- presença: cada usuário grava "estou aqui" no servidor de presença e lê quem mais está
local presenceHook -- o menu define: mostra o estado da presença

local function httpRequest(method, url, body)
    local req = requestFn()
    if not req then return nil end
    local ok, r = pcall(req, { Url = url, Method = method, Headers = { ["Content-Type"] = "application/json" }, Body = body })
    if ok and r and r.Body and (r.StatusCode == nil or (r.StatusCode >= 200 and r.StatusCode < 300)) then
        return r.Body
    end
end

local function presenceBase()
    local u = CONFIG.PRESENCE_URL
    if typeof(u) ~= "string" then return end
    u = u:gsub("%s+", ""):gsub("/+$", "")
    if u == "" then return end
    return ("%s/%d/%s"):format(u, game.PlaceId, game.JobId ~= "" and game.JobId or "studio")
end

local function presenceStep()
    local function say(text, bad) if presenceHook then presenceHook(text, bad) end end
    local base = presenceBase()
    if not base then
        tagUsers = {}
        return say("Sem servidor de presença: só você vê sua tag (defina PRESENCE_URL)", false)
    end
    if not CONFIG.SHOW_TAGS then
        tagUsers = {}
        return say("Tags desligadas", false)
    end
    if CONFIG.SHARE_PRESENCE then
        httpRequest("PUT", ("%s/u%d.json"):format(base, player.UserId),
            HttpService:JSONEncode({ t = os.time(), p = myPlatform }))
    end
    local body = httpRequest("GET", base .. ".json")
    if not body then return say("Falha ao falar com o servidor de presença", true) end

    local ok, data = pcall(function() return HttpService:JSONDecode(body) end)
    local users, n, now = {}, 0, os.time()
    if ok and typeof(data) == "table" then
        for key, info in pairs(data) do
            local id = tonumber(tostring(key):match("^u(%d+)$"))
            if id and typeof(info) == "table" and typeof(info.t) == "number" and math.abs(now - info.t) < 120 then
                users[id] = (info.p == "mobile" or info.p == "console") and info.p or "pc"
                n += 1
            end
        end
    end
    tagUsers = users
    say(("%d usuário(s) com o script neste servidor"):format(n), false)
end

task.spawn(function()
    while alive do
        pcall(presenceStep)
        for _ = 1, 20 do
            if not alive then return end
            task.wait(1)
        end
    end
end)

table.insert(killHooks, function()
    for _, p in ipairs(Players:GetPlayers()) do
        local head = headOf(p)
        local tag = head and head:FindFirstChild("KaosTag")
        if tag then tag:Destroy() end
    end
    local base = presenceBase()
    if base and CONFIG.SHARE_PRESENCE then
        task.spawn(httpRequest, "DELETE", ("%s/u%d.json"):format(base, player.UserId))
    end
end)

----------------------------------------------------------------
-- MENU
----------------------------------------------------------------
local function buildMenu()
    local parent
    if typeof(gethui) == "function" then
        parent = gethui()
    else
        local ok, core = pcall(function() return game:GetService("CoreGui") end)
        parent = ok and core or player:WaitForChild("PlayerGui")
    end
    local old = parent:FindFirstChild("KaosMenu")
    if old then old:Destroy() end

    local gui = new("ScreenGui", { Name = "KaosMenu", ResetOnSpawn = false,
        ZIndexBehavior = Enum.ZIndexBehavior.Sibling, DisplayOrder = 999 })
    if not pcall(function() gui.Parent = parent end) then gui.Parent = player:WaitForChild("PlayerGui") end
    menuGui = gui

    local refreshers, logLabels = {}, {}
    local function refreshAll() for _, f in ipairs(refreshers) do f() end end
    local nickBox, runNow, loadServers, renderFavs, showPage, renderPlayers, setRvSub
    local capturingKey = false
    local rovibesOnly = {} -- elementos que só aparecem no Ro-vibes
    local rvName           -- nome do jogo na aba exclusiva
    local gameIcon = "rbxthumb://type=GameIcon&id=" .. game.GameId .. "&w=150&h=150"

    local function useNick(name)
        CONFIG.TARGET_NICK = name
        nickBox.Text = name
    end
    runNow = function()
        local t = nickBox.Text:gsub("%s+", "")
        if t ~= "" then CONFIG.TARGET_NICK = t end
        nickBox.Text = CONFIG.TARGET_NICK
        task.spawn(doRoutine)
    end
    local function openPage(key)
        showPage(key)
        if key == "servers" then loadServers() end
    end

    ------------------------------------------------------------
    -- janela
    ------------------------------------------------------------
    local W, H = 680, 430
    local main = new("Frame", {
        Size = UDim2.new(0, W, 0, H), Position = UDim2.new(0.5, -W / 2, 0.5, -H / 2),
        BackgroundColor3 = C.bg, BorderSizePixel = 0, ClipsDescendants = true, Active = true,
    }, gui)
    round(main, 14); stroke(main, C.blood, 2)

    -- sangue pingando a partir da linha y
    local function drips(target, y, minLen, maxLen, z, seed)
        local rnd = Random.new(seed)
        local x = rnd:NextInteger(8, 24)
        while x < W - 10 do
            local len, w = rnd:NextInteger(minLen, maxLen), rnd:NextInteger(3, 6)
            local shade = (rnd:NextInteger(0, 1) == 0) and C.blood or C.bloodDark
            round(new("Frame", { Size = UDim2.new(0, w, 0, len), Position = UDim2.new(0, x, 0, y),
                BackgroundColor3 = shade, BorderSizePixel = 0, ZIndex = z }, target), w // 2)
            local dw = w + 3
            round(new("Frame", { Size = UDim2.new(0, dw, 0, dw + 2), Position = UDim2.new(0, x - 1, 0, y + len - dw),
                BackgroundColor3 = shade, BorderSizePixel = 0, ZIndex = z }, target), 99)
            x += rnd:NextInteger(16, 40)
        end
    end

    local function gradient(o, rot)
        new("UIGradient", { Color = ColorSequence.new(Color3.fromRGB(240, 70, 70), Color3.fromRGB(150, 10, 20)),
            Rotation = rot or 90 }, o)
    end

    -- header
    local header = new("Frame", { Size = UDim2.new(1, 0, 0, 54), BackgroundColor3 = C.bg, BorderSizePixel = 0 }, main)
    new("Frame", { Size = UDim2.new(1, 0, 0, 4), BackgroundColor3 = C.blood, BorderSizePixel = 0, ZIndex = 0 }, header)
    drips(header, 0, 8, 32, 0, 11)
    new("Frame", { Size = UDim2.new(1, 0, 0, 2), Position = UDim2.new(0, 0, 1, -2),
        BackgroundColor3 = C.blood, BorderSizePixel = 0 }, header)

    local logo = new("Frame", { Size = UDim2.new(0, 24, 0, 24), Position = UDim2.new(0, 20, 0, 15),
        BackgroundColor3 = C.accent, Rotation = 45, BorderSizePixel = 0 }, header)
    round(logo, 6); gradient(logo)
    label(header, "K", 13, C.text, FONTB, UDim2.new(0, 20, 0, 15), UDim2.new(0, 24, 0, 24), CENTER)
    label(header, "KAOS", 18, C.text, FONTB, UDim2.new(0, 56, 0, 8), UDim2.new(0, 150, 0, 20))
    label(header, "Seu espaço no jogo", 10, C.muted, FONT, UDim2.new(0, 56, 0, 29), UDim2.new(0, 150, 0, 14))

    local searchBox = new("TextBox", {
        Size = UDim2.new(0, 250, 0, 32), Position = UDim2.new(0, 214, 0, 11),
        BackgroundColor3 = C.panel, Text = "", PlaceholderText = "Buscar funções e ajustes",
        TextColor3 = C.text, PlaceholderColor3 = C.muted, Font = FONT, TextSize = 12,
        TextXAlignment = LEFT, ClearTextOnFocus = false, BorderSizePixel = 0,
    }, header)
    round(searchBox, 10); stroke(searchBox)
    new("UIPadding", { PaddingLeft = UDim.new(0, 12), PaddingRight = UDim.new(0, 12) }, searchBox)

    round(new("Frame", { Size = UDim2.new(0, 6, 0, 6), Position = UDim2.new(0, 484, 0, 24),
        BackgroundColor3 = C.ok, BorderSizePixel = 0 }, header), 3)
    label(header, "Conectado", 10, C.ok, FONTB, UDim2.new(0, 496, 0, 18), UDim2.new(0, 70, 0, 18))

    local function headerBtn(text, x)
        local b = button(header, text, C.panel, UDim2.new(0, 30, 0, 30), UDim2.new(1, x, 0, 12), 14)
        stroke(b)
        b.MouseButton1Click:Connect(function() main.Visible = false end) -- RightShift mostra de novo
    end
    headerBtn("-", -74)
    headerBtn("X", -38)

    -- barra de status
    local statusBar = new("Frame", { Size = UDim2.new(1, 0, 0, 24), Position = UDim2.new(0, 0, 1, -24),
        BackgroundColor3 = C.bg, BorderSizePixel = 0 }, main)
    new("Frame", { Size = UDim2.new(1, 0, 0, 1), BackgroundColor3 = C.line, BorderSizePixel = 0 }, statusBar)
    table.insert(logLabels, label(statusBar, "Pronto", 10, C.muted, FONT, UDim2.new(0, 14, 0, 5), UDim2.new(1, -200, 0, 14)))
    local fpsLabel = label(statusBar, "FPS --   -- ms", 10, C.ok, FONTB, UDim2.new(1, -170, 0, 5),
        UDim2.new(0, 156, 0, 14), RIGHT)

    -- sidebar + perfil
    local side = new("Frame", { Size = UDim2.new(0, 150, 1, -78), Position = UDim2.new(0, 0, 0, 54),
        BackgroundColor3 = C.side, BorderSizePixel = 0 }, main)
    new("Frame", { Size = UDim2.new(0, 1, 1, 0), Position = UDim2.new(1, -1, 0, 0),
        BackgroundColor3 = C.line, BorderSizePixel = 0 }, side)
    label(side, "NAVEGAÇÃO", 9, C.muted, FONTB, UDim2.new(0, 16, 0, 14), UDim2.new(1, -32, 0, 12))

    local prof = new("Frame", { Size = UDim2.new(1, -16, 0, 58), Position = UDim2.new(0, 8, 1, -66),
        BackgroundColor3 = C.panel, BorderSizePixel = 0 }, side)
    round(prof, 10); stroke(prof)
    local avatarImg = new("ImageLabel", { Size = UDim2.new(0, 30, 0, 30), Position = UDim2.new(0, 8, 0, 8),
        BackgroundColor3 = C.panel2, BorderSizePixel = 0, Image = "" }, prof)
    round(avatarImg, 15)
    loadThumb(avatarImg, player.UserId)
    label(prof, player.DisplayName, 11, C.text, FONTB, UDim2.new(0, 46, 0, 8), UDim2.new(1, -52, 0, 14))
    label(prof, "@" .. player.Name, 9, C.accent, FONT, UDim2.new(0, 46, 0, 23), UDim2.new(1, -52, 0, 12))
    rankTag(prof, UDim2.new(0, 46, 0, 38))

    ------------------------------------------------------------
    -- páginas e componentes
    ------------------------------------------------------------
    local pagesHolder = new("Frame", { Size = UDim2.new(1, -150, 1, -78), Position = UDim2.new(0, 150, 0, 54),
        BackgroundTransparency = 1, ClipsDescendants = true }, main)
    local pages, navButtons, currentPage = {}, {}, "home"

    local function newPage(key, title, sub)
        local sf = new("ScrollingFrame", {
            BackgroundTransparency = 1, BorderSizePixel = 0, Size = UDim2.new(1, 0, 1, 0),
            CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y,
            ScrollBarThickness = 3, ScrollBarImageColor3 = C.accent, Visible = false,
        }, pagesHolder)
        new("UIPadding", { PaddingTop = UDim.new(0, 16), PaddingBottom = UDim.new(0, 16),
            PaddingLeft = UDim.new(0, 16), PaddingRight = UDim.new(0, 16) }, sf)
        new("UIListLayout", { Padding = UDim.new(0, 10), SortOrder = Enum.SortOrder.LayoutOrder }, sf)
        pages[key] = sf
        if title then
            local f = ordered(new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 40) }, sf))
            label(f, title, 20, C.text, FONTB, UDim2.new(), UDim2.new(1, 0, 0, 24))
            label(f, sub, 10, C.muted, FONT, UDim2.new(0, 0, 0, 26), UDim2.new(1, 0, 0, 12))
        end
        return sf
    end

    local function panel(target, h)
        local p = ordered(new("Frame", { Size = UDim2.new(1, 0, 0, h), BackgroundColor3 = C.panel,
            BorderSizePixel = 0 }, target))
        round(p, 12); stroke(p)
        return p
    end

    local function grid(target, cols, h)
        local f = ordered(new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 0),
            AutomaticSize = Enum.AutomaticSize.Y }, target))
        new("UIGridLayout", {
            CellSize = UDim2.new(1 / cols, -(10 * (cols - 1)) / cols, 0, h),
            CellPadding = UDim2.new(0, 10, 0, 10), SortOrder = Enum.SortOrder.LayoutOrder,
        }, f)
        return f
    end

    -- tile base (título + subtítulo) usado pelos toggles e ações
    local function tile(target, title, sub, subColor)
        local b = ordered(new("TextButton", { Text = "", AutoButtonColor = false, BackgroundColor3 = C.panel,
            Size = UDim2.new(1, 0, 0, 56), BorderSizePixel = 0 }, target))
        round(b, 10)
        local st = stroke(b)
        label(b, title, 12, C.text, FONTB, UDim2.new(0, 14, 0, 12), UDim2.new(1, -28, 0, 16))
        return b, st, label(b, sub, 10, subColor or C.muted, FONT, UDim2.new(0, 14, 0, 32), UDim2.new(1, -28, 0, 14))
    end

    local function toggleTile(target, title, get, set)
        local b, st, sub = tile(target, title, "")
        local function refresh()
            local on = get()
            sub.Text = on and "Ativado" or "Desativado"
            sub.TextColor3 = on and C.ok or C.muted
            st.Color = on and C.accent or C.line
            b.BackgroundColor3 = on and C.panel2 or C.panel
        end
        b.MouseButton1Click:Connect(function() set(not get()); refreshAll() end)
        table.insert(refreshers, refresh)
        refresh()
        return b
    end

    local function actionTile(target, title, sub, fn)
        local b = tile(target, title, sub, C.accent)
        b.AutoButtonColor = true
        b.MouseButton1Click:Connect(fn)
        return b
    end

    local function primaryButton(target, text, fn)
        local b = ordered(button(target, text, C.accent, UDim2.new(1, 0, 0, 38), nil, 13, 10))
        gradient(b)
        b.MouseButton1Click:Connect(fn)
    end

    -- linha de configuração (título + descrição + caixa de valor)
    local function settingRow(target, title, desc, key, numeric)
        local p = panel(target, 54)
        label(p, title, 12, C.text, FONTB, UDim2.new(0, 16, 0, 10), UDim2.new(1, -190, 0, 16))
        label(p, desc, 10, C.muted, FONT, UDim2.new(0, 16, 0, 29), UDim2.new(1, -190, 0, 14))
        local tb = textBox(p, tostring(CONFIG[key]), UDim2.new(0, 140, 0, 30), UDim2.new(1, -156, 0.5, -15))
        tb.FocusLost:Connect(function()
            if numeric then
                local n = tonumber(tb.Text)
                if n and n >= 0 then CONFIG[key] = n end
            else
                local t = tb.Text:gsub("^%s+", ""):gsub("%s+$", "")
                if t ~= "" then CONFIG[key] = t end
            end
            tb.Text = tostring(CONFIG[key])
        end)
        return p
    end

    ------------------------------------------------------------
    -- PÁGINA: INÍCIO
    ------------------------------------------------------------
    local home = newPage("home", "Início", "Acesso rápido às suas funções.")

    local banner = panel(home, 120)
    banner.ClipsDescendants = true
    stroke(banner, C.accentDim)
    new("UIGradient", { Color = ColorSequence.new(Color3.fromRGB(70, 10, 16), Color3.fromRGB(14, 6, 8)),
        Rotation = 20 }, banner)
    label(banner, "BEM-VINDO DE VOLTA", 9, C.accent, FONTB, UDim2.new(0, 20, 0, 16), UDim2.new(0, 200, 0, 12))
    label(banner, "KAOS", 30, C.text, FONTB, UDim2.new(0, 20, 0, 30), UDim2.new(0, 260, 0, 32))
    label(banner, "Copie avatares do seu jeito.", 12, C.muted, FONT, UDim2.new(0, 20, 0, 68), UDim2.new(0, 260, 0, 16))
    new("Frame", { Size = UDim2.new(0, 34, 0, 2), Position = UDim2.new(0, 20, 0, 90),
        BackgroundColor3 = C.accent, BorderSizePixel = 0 }, banner)

    local nameRow = new("Frame", { BackgroundTransparency = 1, Position = UDim2.new(0, 20, 0, 96),
        Size = UDim2.new(1, -40, 0, 14) }, banner)
    new("UIListLayout", { FillDirection = Enum.FillDirection.Horizontal, Padding = UDim.new(0, 8),
        VerticalAlignment = Enum.VerticalAlignment.Center }, nameRow)
    local nameLbl = label(nameRow, player.DisplayName, 11, C.text, FONTB, nil, UDim2.new(0, 0, 0, 14))
    nameLbl.AutomaticSize = Enum.AutomaticSize.X
    nameLbl.TextTruncate = Enum.TextTruncate.None
    rankTag(nameRow)

    -- decoração do banner
    local d1 = new("Frame", { Size = UDim2.new(0, 120, 0, 120), Position = UDim2.new(1, -90, 0.5, -60),
        BackgroundColor3 = C.accentDim, BackgroundTransparency = 0.6, Rotation = 45, BorderSizePixel = 0 }, banner)
    round(d1, 18); stroke(d1, C.accent)
    local d2 = new("Frame", { Size = UDim2.new(0, 84, 0, 84), Position = UDim2.new(1, -150, 0.5, -42),
        BackgroundColor3 = C.accent, Rotation = 45, BorderSizePixel = 0 }, banner)
    round(d2, 14); gradient(d2)
    round(new("Frame", { Size = UDim2.new(0, 12, 0, 12), Position = UDim2.new(1, -128, 0.5, -52),
        BackgroundColor3 = C.text, Rotation = 45, BorderSizePixel = 0 }, banner), 3)

    local cards = grid(home, 2, 56)
    local function navCard(title, sub, glyph, target)
        local b = ordered(new("TextButton", { Text = "", AutoButtonColor = true, BackgroundColor3 = C.panel,
            Size = UDim2.new(1, 0, 0, 56), BorderSizePixel = 0 }, cards))
        round(b, 10); stroke(b)
        local ic = new("Frame", { Size = UDim2.new(0, 34, 0, 34), Position = UDim2.new(0, 12, 0.5, -17),
            BackgroundColor3 = C.panel2, BorderSizePixel = 0 }, b)
        round(ic, 9)
        label(ic, glyph, 11, C.accent, FONTB, nil, UDim2.new(1, 0, 1, 0), CENTER)
        label(b, title, 12, C.text, FONTB, UDim2.new(0, 58, 0, 12), UDim2.new(1, -90, 0, 16))
        label(b, sub, 10, C.muted, FONT, UDim2.new(0, 58, 0, 31), UDim2.new(1, -90, 0, 14))
        label(b, ">", 14, C.muted, FONTB, UDim2.new(1, -26, 0.5, -9), UDim2.new(0, 14, 0, 18), CENTER)
        b.MouseButton1Click:Connect(function() openPage(target) end)
        return b
    end
    table.insert(rovibesOnly, navCard(CONFIG.GAME_TAB_NAME, "Auto equipar avatar", "RV", "rovibes"))
    navCard("Stalk", "Jogadores do servidor", "ST", "stalk")
    navCard("Movement", "Click TP e movimento", "MV", "movement")
    navCard("Configurações", "Item, botão e tempos", "CF", "config")

    local bottom = ordered(new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 176) }, home))

    -- card "agora jogando" (clicável: abre os servidores)
    local now = new("Frame", { Size = UDim2.new(0.42, -5, 1, 0), BackgroundColor3 = C.panel, BorderSizePixel = 0 }, bottom)
    round(now, 12); stroke(now)
    local nowBtn = new("TextButton", { Text = "", BackgroundTransparency = 1, Size = UDim2.new(1, 0, 1, 0),
        AutoButtonColor = false }, now)
    nowBtn.MouseButton1Click:Connect(function() openPage("servers") end)

    label(now, "AGORA JOGANDO", 9, C.accent, FONTB, UDim2.new(0, 16, 0, 14), UDim2.new(1, -32, 0, 12))
    local gameName = label(now, "Carregando...", 15, C.text, FONTB, UDim2.new(0, 16, 0, 34), UDim2.new(1, -32, 0, 20))
    local playersLbl = label(now, "", 10, C.muted, FONT, UDim2.new(0, 16, 0, 58), UDim2.new(1, -32, 0, 14))
    label(now, "Funções disponíveis neste jogo.", 10, C.muted, FONT, UDim2.new(0, 16, 0, 84), UDim2.new(1, -32, 0, 14))
    label(now, "Ver servidores ativos >", 10, C.accent, FONTB, UDim2.new(0, 16, 0, 102), UDim2.new(1, -32, 0, 14))

    local copySrv = button(now, "Copiar servidor", C.panel2, UDim2.new(1, -32, 0, 30), UDim2.new(0, 16, 1, -44), 11)
    stroke(copySrv)
    copySrv.MouseButton1Click:Connect(function()
        if typeof(setclipboard) == "function" then
            setclipboard(game.JobId ~= "" and game.JobId or tostring(game.PlaceId))
            copySrv.Text = "Copiado!"
        else
            copySrv.Text = "Sem suporte no executor"
        end
        task.delay(1.5, function() copySrv.Text = "Copiar servidor" end)
    end)

    local function updatePlayers()
        playersLbl.Text = ("%d / %d jogadores"):format(#Players:GetPlayers(), Players.MaxPlayers)
    end
    updatePlayers()
    on(Players.PlayerAdded, updatePlayers)
    on(Players.PlayerRemoving, function() task.defer(updatePlayers) end)

    -- favoritos rápidos
    local favs = new("Frame", { Size = UDim2.new(0.58, -5, 1, 0), Position = UDim2.new(0.42, 5, 0, 0),
        BackgroundColor3 = C.panel, BorderSizePixel = 0 }, bottom)
    round(favs, 12); stroke(favs)
    label(favs, "Seus favoritos", 13, C.text, FONTB, UDim2.new(0, 16, 0, 12), UDim2.new(1, -32, 0, 16))
    label(favs, "Ligue, desligue ou execute rapidamente", 9, C.muted, FONT, UDim2.new(0, 16, 0, 30), UDim2.new(1, -32, 0, 12))
    local favGrid = new("Frame", { BackgroundTransparency = 1, Position = UDim2.new(0, 12, 0, 50),
        Size = UDim2.new(1, -24, 0, 0), AutomaticSize = Enum.AutomaticSize.Y }, favs)
    new("UIGridLayout", { CellSize = UDim2.new(0.5, -5, 0, 56), CellPadding = UDim2.new(0, 10, 0, 8),
        SortOrder = Enum.SortOrder.LayoutOrder }, favGrid)

    local function autoToggle(target)
        return toggleTile(target, "Auto ao morrer", function() return autoEnabled end, function(v) autoEnabled = v end)
    end
    local function screenClickToggle(target)
        return toggleTile(target, "Clique na tela", function() return CONFIG.USE_SCREEN_CLICK end,
            function(v) CONFIG.USE_SCREEN_CLICK = v end)
    end
    local function clickTpToggle(target)
        return toggleTile(target, "Click TP", function() return CONFIG.CLICK_TP end, function(v) CONFIG.CLICK_TP = v end)
    end
    table.insert(rovibesOnly, autoToggle(favGrid))
    table.insert(rovibesOnly, screenClickToggle(favGrid))
    clickTpToggle(favGrid)
    table.insert(rovibesOnly, actionTile(favGrid, "Ativar agora", "Executar", function() runNow() end))

    ------------------------------------------------------------
    -- PÁGINA: ROVIBES > AUTO AVATAR
    ------------------------------------------------------------
    local rvPage = newPage("rovibes", CONFIG.GAME_TAB_NAME, "Funções exclusivas deste jogo.")

    local rvBanner = panel(rvPage, 64)
    round(new("ImageLabel", { Size = UDim2.new(0, 44, 0, 44), Position = UDim2.new(0, 12, 0, 10),
        BackgroundColor3 = C.panel2, BorderSizePixel = 0, Image = gameIcon }, rvBanner), 10)
    rvName = label(rvBanner, CONFIG.GAME_TAB_NAME, 14, C.text, FONTB, UDim2.new(0, 68, 0, 12), UDim2.new(1, -80, 0, 18))
    label(rvBanner, "Auto avatar e proteções", 10, C.muted, FONT,
        UDim2.new(0, 68, 0, 34), UDim2.new(1, -80, 0, 14))

    -- sub-abas: Auto Avatar | Proteção
    local subBar = grid(rvPage, 2, 34)
    local subBtns = {}
    for _, def in ipairs({ { "avatar", "Auto Avatar" }, { "prot", "Proteção" } }) do
        local b = ordered(button(subBar, def[2], C.panel, nil, nil, 12, 9))
        subBtns[def[1]] = { btn = b, stroke = stroke(b) }
        b.MouseButton1Click:Connect(function() setRvSub(def[1]) end)
    end

    local function section(target)
        local f = ordered(new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 0),
            AutomaticSize = Enum.AutomaticSize.Y }, target))
        new("UIListLayout", { Padding = UDim.new(0, 10), SortOrder = Enum.SortOrder.LayoutOrder }, f)
        return f
    end
    local av   = section(rvPage) -- conteúdo do Auto Avatar
    local prot = section(rvPage) -- conteúdo da Proteção

    setRvSub = function(key)
        av.Visible, prot.Visible = (key == "avatar"), (key == "prot")
        for k, sb in pairs(subBtns) do
            local active = (k == key)
            sb.btn.BackgroundColor3 = active and C.accentDim or C.panel
            sb.stroke.Color = active and C.accent or C.line
        end
    end
    setRvSub("avatar")

    local nickPanel = panel(av, 118)
    label(nickPanel, "Nickname alvo", 12, C.text, FONTB, UDim2.new(0, 16, 0, 12), UDim2.new(1, -32, 0, 16))
    label(nickPanel, "Jogador cuja aparência será copiada", 10, C.muted, FONT, UDim2.new(0, 16, 0, 30), UDim2.new(1, -32, 0, 12))
    nickBox = textBox(nickPanel, CONFIG.TARGET_NICK, UDim2.new(1, -240, 0, 32), UDim2.new(0, 16, 0, 52), 13)
    nickBox.PlaceholderText = "nickname"
    new("UIPadding", { PaddingLeft = UDim.new(0, 10) }, nickBox)
    nickBox.FocusLost:Connect(function()
        local t = nickBox.Text:gsub("%s+", "")
        if t ~= "" then CONFIG.TARGET_NICK = t end
        nickBox.Text = CONFIG.TARGET_NICK
    end)

    local verifyBtn = button(nickPanel, "Verificar", C.panel2, UDim2.new(0, 94, 0, 32), UDim2.new(1, -110, 0, 52))
    stroke(verifyBtn)
    local favBtn = button(nickPanel, "+ Favorito", C.accentDim, UDim2.new(0, 100, 0, 32), UDim2.new(1, -216, 0, 52))
    stroke(favBtn, C.accent)
    local verifyLbl = label(nickPanel, "", 10, C.muted, FONT, UDim2.new(0, 16, 0, 92), UDim2.new(1, -32, 0, 14))

    local function say(lbl, text, color) lbl.Text = text; lbl.TextColor3 = color end

    verifyBtn.MouseButton1Click:Connect(function()
        nickBox:ReleaseFocus()
        say(verifyLbl, "Verificando...", C.muted)
        task.spawn(function()
            local exists, userId = usernameExists(CONFIG.TARGET_NICK)
            if exists then
                say(verifyLbl, ("Usuário encontrado (ID %d)"):format(userId), C.ok)
            else
                say(verifyLbl, "Usuário não existe", C.bad)
            end
        end)
    end)

    favBtn.MouseButton1Click:Connect(function()
        nickBox:ReleaseFocus()
        local name = CONFIG.TARGET_NICK
        if hasFavorite(name) then return say(verifyLbl, "Esse nick já está nos favoritos", C.muted) end
        say(verifyLbl, "Verificando...", C.muted)
        task.spawn(function()
            if usernameExists(name) then
                table.insert(favorites, name)
                saveFavorites()
                renderFavs()
                say(verifyLbl, "Salvo nos favoritos", C.ok)
            else
                say(verifyLbl, "Usuário não existe", C.bad)
            end
        end)
    end)

    local avGrid = grid(av, 2, 56)
    autoToggle(avGrid)
    screenClickToggle(avGrid)
    toggleTile(avGrid, "Skin ao dar /re", function() return CONFIG.AUTO_SKIN_RE end,
        function(v) CONFIG.AUTO_SKIN_RE = v end)
    primaryButton(av, "Ativar agora", function() runNow() end)

    -- nicks favoritos
    local favPanel = ordered(new("Frame", { Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
        BackgroundColor3 = C.panel, BorderSizePixel = 0 }, av))
    round(favPanel, 12); stroke(favPanel)
    new("UIPadding", { PaddingTop = UDim.new(0, 12), PaddingBottom = UDim.new(0, 12),
        PaddingLeft = UDim.new(0, 16), PaddingRight = UDim.new(0, 16) }, favPanel)
    new("UIListLayout", { Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder }, favPanel)

    local favHead = ordered(new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 32) }, favPanel))
    label(favHead, "Nicks favoritos", 12, C.text, FONTB, nil, UDim2.new(1, 0, 0, 16))
    label(favHead, "Salve nicks para usar com um clique", 10, C.muted, FONT, UDim2.new(0, 0, 0, 18), UDim2.new(1, 0, 0, 12))

    local favRows = {}
    renderFavs = function()
        for _, r in ipairs(favRows) do r:Destroy() end
        favRows = {}
        if #favorites == 0 then
            table.insert(favRows, ordered(label(favPanel, "Nenhum nick salvo ainda.", 10, C.muted, FONT,
                nil, UDim2.new(1, 0, 0, 16))))
            return
        end
        for _, name in ipairs(favorites) do
            local row = ordered(new("Frame", { BackgroundColor3 = C.bg, Size = UDim2.new(1, 0, 0, 34),
                BorderSizePixel = 0 }, favPanel))
            round(row, 8); stroke(row)
            table.insert(favRows, row)

            local nameBtn = new("TextButton", { BackgroundTransparency = 1, Text = name, TextColor3 = C.text,
                Font = FONTB, TextSize = 12, TextXAlignment = LEFT, TextTruncate = Enum.TextTruncate.AtEnd,
                Size = UDim2.new(1, -160, 1, 0), Position = UDim2.new(0, 12, 0, 0) }, row)
            nameBtn.MouseButton1Click:Connect(function() useNick(name) end)

            miniButton(row, "Usar", -146, 48, C.panel2).MouseButton1Click:Connect(function() useNick(name) end)
            miniButton(row, "Copiar", -94, 60, C.accentDim).MouseButton1Click:Connect(function()
                useNick(name); runNow()
            end)
            miniButton(row, "X", -30, 22, C.bad).MouseButton1Click:Connect(function()
                local idx = hasFavorite(name)
                if idx then table.remove(favorites, idx) end
                saveFavorites()
                renderFavs()
            end)
        end
    end
    renderFavs()

    local logPanel = panel(av, 62)
    label(logPanel, "ÚLTIMA AÇÃO", 9, C.accent, FONTB, UDim2.new(0, 16, 0, 12), UDim2.new(1, -32, 0, 12))
    table.insert(logLabels, label(logPanel, "Nada executado ainda.", 11, C.muted, FONT,
        UDim2.new(0, 16, 0, 30), UDim2.new(1, -32, 0, 16)))

    ------------------------------------------------------------
    -- PÁGINA: ROVIBES > PROTEÇÃO
    ------------------------------------------------------------
    local protGrid = grid(prot, 2, 56)
    toggleTile(protGrid, "Anti Fling", function() return CONFIG.ANTI_FLING end,
        function(v) CONFIG.ANTI_FLING = v end)
    toggleTile(protGrid, "Anti Algema (/re)", function() return CONFIG.ANTI_CUFF end,
        function(v) CONFIG.ANTI_CUFF = v end)

    settingRow(prot, "Limite do Anti Fling", "Velocidade acima disso é zerada", "ANTI_FLING_MAX_VEL", true)
    settingRow(prot, "Comando de respawn", "Enviado no chat quando algemado", "RE_COMMAND", false)

    -- lista de palavras separadas por vírgula (palavras da algema / palavras ignoradas)
    local function wordsRow(title, desc, key)
        local row = panel(prot, 54)
        label(row, title, 12, C.text, FONTB, UDim2.new(0, 16, 0, 10), UDim2.new(1, -250, 0, 16))
        label(row, desc, 10, C.muted, FONT, UDim2.new(0, 16, 0, 29), UDim2.new(1, -250, 0, 14))
        local box = textBox(row, table.concat(CONFIG[key], ", "), UDim2.new(0, 200, 0, 30), UDim2.new(1, -216, 0.5, -15))
        box.FocusLost:Connect(function()
            local list = {}
            for w in box.Text:gmatch("[^,]+") do
                w = w:gsub("^%s+", ""):gsub("%s+$", ""):lower()
                if w ~= "" then table.insert(list, w) end
            end
            if #list > 0 or key == "CUFF_IGNORE" then CONFIG[key] = list end
            box.Text = table.concat(CONFIG[key], ", ")
        end)
    end
    wordsRow("Palavras da algema", "Nome de objeto/atributo, separado por vírgula", "CUFF_KEYWORDS")
    wordsRow("Palavras ignoradas", "Nomes com isso nunca contam como algema", "CUFF_IGNORE")

    local testGrid = grid(prot, 3, 34)
    local testRe  = ordered(button(testGrid, "Testar /re", C.accentDim, nil, nil, 11, 9))
    stroke(testRe, C.accent)
    local testDet = ordered(button(testGrid, "Testar detecção", C.panel, nil, nil, 11, 9))
    stroke(testDet)
    local calBtn  = ordered(button(testGrid, "Calibrar (sem algema)", C.panel, nil, nil, 11, 9))
    stroke(calBtn)
    testRe.MouseButton1Click:Connect(function()
        protectLog(requestRe() and ("Comando " .. CONFIG.RE_COMMAND .. " enviado") or "Não consegui enviar o comando no chat",
            false)
    end)
    testDet.MouseButton1Click:Connect(function()
        local m = cuffMatches()
        if #m == 0 then return protectLog("Nenhuma algema detectada agora", false) end
        local names = {}
        for i = 1, math.min(#m, 4) do table.insert(names, m[i].text) end
        protectLog("Detectado: " .. table.concat(names, ", ") .. (#m > 4 and " ..." or ""), false)
    end)
    calBtn.MouseButton1Click:Connect(function()
        protectLog(("Calibrado: %d item(ns) atuais serão ignorados"):format(calibrateCuff()), false)
    end)

    local protLogPanel = panel(prot, 62)
    label(protLogPanel, "ÚLTIMA PROTEÇÃO", 9, C.accent, FONTB, UDim2.new(0, 16, 0, 12), UDim2.new(1, -32, 0, 12))
    local protLog = label(protLogPanel, "Nada acionado ainda.", 11, C.muted, FONT,
        UDim2.new(0, 16, 0, 30), UDim2.new(1, -32, 0, 16))
    protectHook = function(msg, isWarn)
        protLog.Text = msg
        protLog.TextColor3 = isWarn and C.bad or C.ok
    end

    local protInfo = panel(prot, 96)
    label(protInfo, "COMO FUNCIONA", 9, C.accent, FONTB, UDim2.new(0, 16, 0, 12), UDim2.new(1, -32, 0, 12))
    label(protInfo, "Anti Fling: tira a colisão dos outros jogadores e zera velocidades absurdas.", 10, C.muted, FONT,
        UDim2.new(0, 16, 0, 30), UDim2.new(1, -32, 0, 14))
    label(protInfo, "Anti Algema: ao achar algema (objeto/atributo com as palavras acima), envia o /re.", 10, C.muted, FONT,
        UDim2.new(0, 16, 0, 48), UDim2.new(1, -32, 0, 14))
    label(protInfo, "Sem algema, clique em Calibrar. Algemado, use Testar detecção para ver o nome.", 10, C.muted, FONT,
        UDim2.new(0, 16, 0, 66), UDim2.new(1, -32, 0, 14))

    ------------------------------------------------------------
    -- PÁGINA: STALK
    ------------------------------------------------------------
    local sk = newPage("stalk", "Stalk", "Jogadores online neste servidor.")

    local skFilter = ordered(new("TextBox", { Size = UDim2.new(1, 0, 0, 32), BackgroundColor3 = C.panel, Text = "",
        PlaceholderText = "Filtrar jogadores", TextColor3 = C.text, PlaceholderColor3 = C.muted, Font = FONT,
        TextSize = 12, TextXAlignment = LEFT, ClearTextOnFocus = false, BorderSizePixel = 0 }, sk))
    round(skFilter, 10); stroke(skFilter)
    new("UIPadding", { PaddingLeft = UDim.new(0, 12), PaddingRight = UDim.new(0, 12) }, skFilter)
    local skCount = ordered(label(sk, "", 10, C.accent, FONTB, nil, UDim2.new(1, 0, 0, 14)))
    local skList = ordered(new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 0),
        AutomaticSize = Enum.AutomaticSize.Y }, sk))
    new("UIListLayout", { Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder }, skList)

    local selected, spectating, attachMode, attachTarget, statusMsg
    local ui = {} -- botões/labels da linha expandida atual

    local function refreshDetail(msg)
        if msg then statusMsg = msg end
        if not selected or not ui.spectBtn then return end
        local isSpec = (spectating == selected)
        ui.spectBtn.Text = isSpec and "Parar de spectar" or "Spectar"
        ui.spectBtn.BackgroundColor3 = isSpec and C.bad or C.accent
        ui.status.Text = statusMsg or (isSpec and "Spectando agora" or "Selecionado")
        ui.status.TextColor3 = isSpec and C.ok or C.muted

        local mine   = (attachTarget == selected)
        local stuck  = mine and attachMode == "stick"
        local seated = mine and attachMode == "head"
        ui.stickBtn.Text = stuck and "Soltar" or "Grudar"
        ui.stickBtn.BackgroundColor3 = stuck and C.bad or C.accentDim
        ui.headBtn.Text = seated and "Descer da cabeça" or "Sentar na cabeça"
        ui.headBtn.BackgroundColor3 = seated and C.bad or C.accentDim
    end

    local function stopSpectate()
        spectating = nil
        local hum = humanoid(char())
        if workspace.CurrentCamera and hum then workspace.CurrentCamera.CameraSubject = hum end
    end

    local function startSpectate(p)
        local hum = humanoid(p.Character)
        if not hum then return refreshDetail("Jogador sem personagem agora") end
        spectating = p
        workspace.CurrentCamera.CameraSubject = hum
        statusMsg = nil
        refreshDetail()
    end

    local function stopAttach(msg)
        attachMode, attachTarget = nil, nil
        local hum = humanoid(char())
        if hum then hum.Sit = false end
        refreshDetail(msg)
    end

    local function startAttach(p, mode)
        if attachMode == mode and attachTarget == p then return stopAttach("Solto") end
        attachMode, attachTarget = mode, p
        refreshDetail(mode == "stick" and ("Grudado em " .. p.Name) or ("Sentado na cabeça de " .. p.Name))
    end

    local function deselect()
        if spectating then stopSpectate() end
        if attachMode then stopAttach() end
        selected, statusMsg = nil, nil
        renderPlayers()
    end
    table.insert(killHooks, function()
        if spectating then stopSpectate() end
        if attachMode then stopAttach() end
    end)

    -- mantém você grudado/sentado no alvo e a câmera nele (a cada frame)
    on(RunService.Heartbeat, function()
        if attachMode then
            if not attachTarget or attachTarget.Parent ~= Players then
                stopAttach("Jogador saiu do servidor")
            else
                local myChar, tChar = char(), attachTarget.Character
                local myHrp, tHrp = root(myChar), root(tChar)
                if myHrp and tHrp then
                    if attachMode == "stick" then
                        myHrp.CFrame = tHrp.CFrame * CFrame.new(0, 0, CONFIG.STICK_DISTANCE)
                    else
                        local head = tChar:FindFirstChild("Head") or tHrp
                        myHrp.CFrame = head.CFrame * CFrame.new(0, head.Size.Y / 2 + CONFIG.HEADSIT_HEIGHT, 0)
                        local hum = humanoid(myChar)
                        if hum and not hum.Sit then hum.Sit = true end
                    end
                    myHrp.AssemblyLinearVelocity = Vector3.zero
                end
            end
        end

        if spectating then
            if spectating.Parent ~= Players then
                stopSpectate()
                if selected == spectating then refreshDetail("Jogador saiu do servidor") end
            else
                local cam, hum = workspace.CurrentCamera, humanoid(spectating.Character)
                if cam and hum and cam.CameraSubject ~= hum then cam.CameraSubject = hum end
            end
        end
    end)

    renderPlayers = function()
        if selected and selected.Parent ~= Players then
            if spectating then stopSpectate() end
            if attachMode then stopAttach() end
            selected = nil
        end
        ui = {}
        for _, ch in ipairs(skList:GetChildren()) do
            if ch:IsA("GuiObject") then ch:Destroy() end
        end

        local q = skFilter.Text:lower():gsub("^%s+", ""):gsub("%s+$", "")
        local list = {}
        for _, p in ipairs(Players:GetPlayers()) do
            if q == "" or p.Name:lower():find(q, 1, true) or p.DisplayName:lower():find(q, 1, true) then
                table.insert(list, p)
            end
        end
        table.sort(list, function(a, b) return a.Name:lower() < b.Name:lower() end)
        skCount.Text = ("%d jogador(es) no servidor%s"):format(#Players:GetPlayers(),
            q ~= "" and (" - mostrando " .. #list) or "")

        for i, p in ipairs(list) do
            local isMe = (p == player)
            local expanded = (selected == p) and not isMe

            local row = new("Frame", { BackgroundColor3 = expanded and C.panel2 or C.panel,
                Size = UDim2.new(1, 0, 0, expanded and (isRovibes and 182 or 140) or 48), BorderSizePixel = 0,
                LayoutOrder = i, ClipsDescendants = true }, skList)
            round(row, 10); stroke(row, expanded and C.accent or C.line)

            local hdr = new("TextButton", { Text = "", AutoButtonColor = false, BackgroundTransparency = 1,
                Size = UDim2.new(1, 0, 0, 48) }, row)
            if not isMe then
                hdr.MouseButton1Click:Connect(function()
                    if selected == p then return deselect() end
                    selected, statusMsg = p, nil
                    renderPlayers()
                end)
            end

            local img = new("ImageLabel", { Size = UDim2.new(0, 32, 0, 32), Position = UDim2.new(0, 10, 0, 8),
                BackgroundColor3 = C.panel2, BorderSizePixel = 0, Image = "" }, hdr)
            round(img, 16)
            loadThumb(img, p.UserId)

            local nameW = UDim2.new(1, expanded and -310 or -230, 0, 16)
            label(hdr, p.DisplayName .. (isMe and "  (você)" or ""), 12, C.text, FONTB, UDim2.new(0, 52, 0, 8), nameW)
            label(hdr, "@" .. p.Name, 10, C.accent, FONT, UDim2.new(0, 52, 0, 26), UDim2.new(nameW.X.Scale, nameW.X.Offset, 0, 14))
            if isMe then rankTag(hdr, UDim2.new(1, -60, 0, 17)) end

            if not isMe and not expanded and isRovibes then
                -- atalhos rápidos
                miniButton(hdr, "Usar", -150, 48, C.panel2).MouseButton1Click:Connect(function() useNick(p.Name) end)
                miniButton(hdr, "Copiar", -98, 60, C.accentDim).MouseButton1Click:Connect(function()
                    useNick(p.Name); runNow()
                end)
                local favB = miniButton(hdr, hasFavorite(p.Name) and "OK" or "+", -34, 26, C.panel2)
                favB.MouseButton1Click:Connect(function()
                    if not hasFavorite(p.Name) then
                        table.insert(favorites, p.Name)
                        saveFavorites()
                        renderFavs()
                    end
                    favB.Text = "OK"
                end)
            elseif expanded then
                ui.status = label(hdr, "", 10, C.muted, FONT, UDim2.new(1, -262, 0, 17), UDim2.new(0, 216, 0, 14), RIGHT)
                miniButton(hdr, "X", -34, 26, C.panel).MouseButton1Click:Connect(deselect)

                -- botões de função (2 colunas x 3 linhas)
                local function fnBtn(text, col, r, color)
                    return button(row, text, color, UDim2.new(0.5, -21, 0, 34),
                        UDim2.new(col * 0.5, col == 0 and 14 or 7, 0, 54 + r * 42), 12, 9)
                end
                ui.spectBtn = fnBtn("Spectar", 0, 0, C.accent)
                local tpBtn = fnBtn("TP até ele", 1, 0, C.accentDim)
                ui.stickBtn = fnBtn("Grudar", 0, 1, C.accentDim)
                ui.headBtn  = fnBtn("Sentar na cabeça", 1, 1, C.accentDim)
                if isRovibes then
                    local useBtn2  = fnBtn("Usar nick", 0, 2, C.panel)
                    local copyBtn2 = fnBtn("Copiar avatar", 1, 2, C.panel)
                    stroke(useBtn2); stroke(copyBtn2)
                    useBtn2.MouseButton1Click:Connect(function()
                        useNick(p.Name); refreshDetail("Nick definido como alvo")
                    end)
                    copyBtn2.MouseButton1Click:Connect(function()
                        useNick(p.Name); runNow(); refreshDetail("Copiando avatar...")
                    end)
                end

                ui.spectBtn.MouseButton1Click:Connect(function()
                    if spectating == p then
                        stopSpectate(); statusMsg = nil; refreshDetail()
                    else
                        startSpectate(p)
                    end
                end)
                tpBtn.MouseButton1Click:Connect(function()
                    local myHrp, tHrp = root(char()), root(p.Character)
                    if myHrp and tHrp then
                        myHrp.CFrame = tHrp.CFrame * CFrame.new(0, 0, 3) -- 3 studs atrás dele
                        refreshDetail("Teleportado até " .. p.Name)
                    else
                        refreshDetail("Não foi possível teleportar agora")
                    end
                end)
                ui.stickBtn.MouseButton1Click:Connect(function() startAttach(p, "stick") end)
                ui.headBtn.MouseButton1Click:Connect(function() startAttach(p, "head") end)
                refreshDetail()
            end
        end
    end

    skFilter:GetPropertyChangedSignal("Text"):Connect(renderPlayers)
    on(Players.PlayerAdded, function() task.defer(renderPlayers) end)
    on(Players.PlayerRemoving, function() task.defer(renderPlayers) end)
    renderPlayers()

    ------------------------------------------------------------
    -- PÁGINA: MOVEMENT
    ------------------------------------------------------------
    local mv = newPage("movement", "Movement", "Movimento e teleporte.")
    local mvGrid = grid(mv, 2, 56)
    clickTpToggle(mvGrid)
    toggleTile(mvGrid, "Exigir CTRL", function() return CONFIG.CLICK_TP_CTRL end,
        function(v) CONFIG.CLICK_TP_CTRL = v end)
    toggleTile(mvGrid, "Anti AFK", function() return CONFIG.ANTI_AFK end, function(v) CONFIG.ANTI_AFK = v end)
    toggleTile(mvGrid, "Walk Speed", function() return CONFIG.WALKSPEED_ON end,
        function(v) CONFIG.WALKSPEED_ON = v end)

    -- seletor de velocidade (arraste a barra)
    local wsPanel = panel(mv, 78)
    label(wsPanel, "Velocidade (WalkSpeed)", 12, C.text, FONTB, UDim2.new(0, 16, 0, 10), UDim2.new(1, -120, 0, 16))
    label(wsPanel, "Arraste a barra e ligue o toggle Walk Speed", 10, C.muted, FONT,
        UDim2.new(0, 16, 0, 28), UDim2.new(1, -120, 0, 12))
    local wsLabel = label(wsPanel, "", 14, C.accent, FONTB, UDim2.new(1, -96, 0, 10), UDim2.new(0, 80, 0, 18), RIGHT)
    local track = new("TextButton", { Text = "", AutoButtonColor = false, BackgroundColor3 = C.bg,
        Size = UDim2.new(1, -32, 0, 10), Position = UDim2.new(0, 16, 0, 54), BorderSizePixel = 0 }, wsPanel)
    round(track, 5); stroke(track)
    local fill = new("Frame", { BackgroundColor3 = C.accent, Size = UDim2.new(0, 0, 1, 0), BorderSizePixel = 0 }, track)
    round(fill, 5)
    local knob = new("Frame", { Size = UDim2.new(0, 16, 0, 16), AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.new(0, 0, 0.5, 0), BackgroundColor3 = C.text, BorderSizePixel = 0 }, track)
    round(knob, 8)

    local WS_MIN, WS_MAX = CONFIG.WALKSPEED_MIN, CONFIG.WALKSPEED_MAX
    local function setWalkSpeed(v)
        v = math.clamp(math.floor(v + 0.5), WS_MIN, WS_MAX)
        CONFIG.WALKSPEED = v
        local a = (v - WS_MIN) / (WS_MAX - WS_MIN)
        fill.Size = UDim2.new(a, 0, 1, 0)
        knob.Position = UDim2.new(a, 0, 0.5, 0)
        wsLabel.Text = tostring(v)
    end
    local sliding = false
    local function fromX(x)
        local a = math.clamp((x - track.AbsolutePosition.X) / math.max(track.AbsoluteSize.X, 1), 0, 1)
        setWalkSpeed(WS_MIN + a * (WS_MAX - WS_MIN))
    end
    track.InputBegan:Connect(function(input)
        if isPointer(input) then
            sliding = true
            fromX(input.Position.X)
        end
    end)
    on(UserInputService.InputChanged, function(input)
        if sliding and (input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch) then
            fromX(input.Position.X)
        end
    end)
    on(UserInputService.InputEnded, function(input)
        if isPointer(input) then sliding = false end
    end)
    setWalkSpeed(CONFIG.WALKSPEED)
    settingRow(mv, "Altura do teleporte", "Metros acima do ponto clicado", "TP_HEIGHT", true)

    local tpInfo = panel(mv, 78)
    label(tpInfo, "COMO USAR", 9, C.accent, FONTB, UDim2.new(0, 16, 0, 12), UDim2.new(1, -32, 0, 12))
    label(tpInfo, "Ligue o Click TP e clique no chão para teleportar até lá.", 11, C.muted, FONT,
        UDim2.new(0, 16, 0, 30), UDim2.new(1, -32, 0, 14))
    label(tpInfo, "Com \"Exigir CTRL\" ligado, segure CTRL ao clicar (evita teleportes sem querer).", 11, C.muted, FONT,
        UDim2.new(0, 16, 0, 48), UDim2.new(1, -32, 0, 14))

    ------------------------------------------------------------
    -- PÁGINA: SERVIDORES
    ------------------------------------------------------------
    local sv = newPage("servers", "Servidores", "Servidores ativos deste jogo, com ping e jogadores.")
    local srvSort, srvBusy, srvData = "players", false, {}

    local ctl = grid(sv, 4, 34)
    local function ctlBtn(text, color, strokeColor)
        local b = ordered(button(ctl, text, color, nil, nil, 11, 9))
        stroke(b, strokeColor)
        return b
    end
    local backBtn    = ctlBtn("< Voltar", C.panel)
    local rejoinBtn  = ctlBtn("Rejoin", C.accentDim, C.accent)
    local refreshBtn = ctlBtn("Atualizar", C.panel)
    local sortBtn    = ctlBtn("Ordem: Players", C.panel)

    local srvStatus = ordered(label(sv, "", 10, C.muted, FONT, nil, UDim2.new(1, 0, 0, 14)))
    local srvList = ordered(new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 0),
        AutomaticSize = Enum.AutomaticSize.Y }, sv))
    new("UIListLayout", { Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder }, srvList)

    local function renderServers()
        for _, ch in ipairs(srvList:GetChildren()) do
            if ch:IsA("GuiObject") then ch:Destroy() end
        end
        local list = table.clone(srvData)
        table.sort(list, function(a, b)
            if srvSort == "ping" then return (a.ping or 1e9) < (b.ping or 1e9) end
            return (a.playing or 0) > (b.playing or 0)
        end)
        if #list == 0 then
            label(srvList, "Nenhum servidor para mostrar.", 11, C.muted, FONT, nil, UDim2.new(1, 0, 0, 30))
            return
        end

        for i, s in ipairs(list) do
            local here = (s.id == game.JobId)
            local row = new("Frame", { BackgroundColor3 = here and C.panel2 or C.panel, LayoutOrder = i,
                Size = UDim2.new(1, 0, 0, 48), BorderSizePixel = 0 }, srvList)
            round(row, 10); stroke(row, here and C.accent or C.line)

            label(row, ("%d / %d jogadores"):format(s.playing or 0, s.maxPlayers or 0), 12, C.text, FONTB,
                UDim2.new(0, 14, 0, 8), UDim2.new(0, 190, 0, 16))
            label(row, (here and "Servidor atual · " or "ID ") .. tostring(s.id or ""):sub(1, 8), 9,
                here and C.accent or C.muted, FONT, UDim2.new(0, 14, 0, 26), UDim2.new(0, 190, 0, 12))

            local ping = s.ping and math.floor(s.ping + 0.5)
            local pingColor = (not ping and C.muted) or (ping < 100 and C.ok) or (ping < 200 and C.warn) or C.bad
            label(row, ping and (ping .. " ms") or "-- ms", 12, pingColor, FONTB,
                UDim2.new(0, 214, 0, 0), UDim2.new(0, 80, 1, 0))

            local joinB = button(row, here and "Rejoin" or "Entrar", here and C.accentDim or C.accent,
                UDim2.new(0, 84, 0, 28), UDim2.new(1, -98, 0.5, -14), 11)
            joinB.MouseButton1Click:Connect(function()
                say(srvStatus, here and "Reentrando no servidor..." or "Teleportando...", C.ok)
                if here then rejoinServer() else joinServer(s.id) end
            end)
        end
    end

    loadServers = function()
        if srvBusy then return end
        srvBusy = true
        say(srvStatus, "Buscando servidores...", C.muted)
        task.spawn(function()
            local all, cursor, pagesDone, err = {}, nil, 0, nil
            repeat
                local url = ("https://games.roblox.com/v1/games/%d/servers/Public?sortOrder=Desc&limit=100")
                    :format(game.PlaceId) .. (cursor and ("&cursor=" .. cursor) or "")
                local body = httpGet(url)
                if not body then err = "Falha na requisição (o executor tem suporte a HTTP?)" break end
                local ok, data = pcall(function() return HttpService:JSONDecode(body) end)
                if not ok or typeof(data) ~= "table" or typeof(data.data) ~= "table" then
                    local e = ok and typeof(data) == "table" and data.errors and data.errors[1]
                    err = (e and e.message) or "Resposta inválida (limite de requisições?)"
                    break
                end
                for _, s in ipairs(data.data) do table.insert(all, s) end
                cursor = data.nextPageCursor
                pagesDone += 1
                srvStatus.Text = ("Buscando... %d servidores"):format(#all)
                if cursor then task.wait(0.4) end
            until not cursor or pagesDone >= CONFIG.SERVER_PAGES or not alive

            if #all > 0 then srvData = all end
            renderServers()
            if err then
                say(srvStatus, (#all > 0 and (#all .. " servidores · aviso: ") or "Erro: ") .. err, C.bad)
            else
                say(srvStatus, ("%d servidores ativos"):format(#all), C.ok)
            end
            srvBusy = false
        end)
    end

    backBtn.MouseButton1Click:Connect(function() showPage("home") end)
    rejoinBtn.MouseButton1Click:Connect(function()
        say(srvStatus, "Reentrando no servidor...", C.ok)
        rejoinServer()
    end)
    refreshBtn.MouseButton1Click:Connect(function() loadServers() end)
    sortBtn.MouseButton1Click:Connect(function()
        srvSort = (srvSort == "players") and "ping" or "players"
        sortBtn.Text = "Ordem: " .. (srvSort == "players" and "Players" or "Ping")
        renderServers()
    end)
    on(TeleportService.TeleportInitFailed, function(_, result, msg)
        say(srvStatus, "Falha ao teleportar: " .. tostring(msg or result), C.bad)
    end)

    ------------------------------------------------------------
    -- PÁGINA: CONFIGURAÇÕES
    ------------------------------------------------------------
    local cfg = newPage("config", "Configurações", "Perfis e preferências do script.")
    settingRow(cfg, "Nome do item", "Tool que será equipado", "TOOL_NAME", false)
    settingRow(cfg, "Texto do botão", "Botão de confirmar (ex: Copy)", "BUTTON_TEXT", false)
    settingRow(cfg, "Tempo após equipar", "Segundos até ativar o item", "DELAY_AFTER_EQUIP", true)
    settingRow(cfg, "Tempo limite", "Segundos esperando a caixa de texto", "TIMEOUT", true)
    settingRow(cfg, "Intervalo de tentativas", "Segundos entre cada clique", "RETRY_EVERY", true)

    -- tags acima da cabeça e detecção do jogo
    local tagGrid = grid(cfg, 2, 56)
    toggleTile(tagGrid, "Mostrar tags", function() return CONFIG.SHOW_TAGS end, function(v) CONFIG.SHOW_TAGS = v end)
    toggleTile(tagGrid, "Aparecer p/ outros", function() return CONFIG.SHARE_PRESENCE end,
        function(v) CONFIG.SHARE_PRESENCE = v end)
    toggleTile(tagGrid, "Forçar aba Rovibes", function() return CONFIG.FORCE_ROVIBES end,
        function(v) CONFIG.FORCE_ROVIBES = v; recomputeGame() end)
    settingRow(cfg, "URL de presença", "Firebase Realtime DB: mostra as tags de outros usuários", "PRESENCE_URL", false)

    local presRow = panel(cfg, 54)
    label(presRow, "Presença", 12, C.text, FONTB, UDim2.new(0, 16, 0, 10), UDim2.new(1, -32, 0, 16))
    local presLbl = label(presRow, "Aguardando...", 10, C.muted, FONT, UDim2.new(0, 16, 0, 29), UDim2.new(1, -32, 0, 14))
    presenceHook = function(text, bad)
        presLbl.Text = text
        presLbl.TextColor3 = bad and C.bad or C.muted
    end

    local gameRow = panel(cfg, 54)
    label(gameRow, "Jogo detectado", 12, C.text, FONTB, UDim2.new(0, 16, 0, 10), UDim2.new(1, -32, 0, 16))
    local gameInfoLbl = label(gameRow, "Carregando...", 10, C.muted, FONT, UDim2.new(0, 16, 0, 29), UDim2.new(1, -32, 0, 14))

    local idRow = panel(cfg, 54)
    label(idRow, "Seu UserId", 12, C.text, FONTB, UDim2.new(0, 16, 0, 10), UDim2.new(1, -190, 0, 16))
    label(idRow, "Coloque em OWNER_IDS no CONFIG (mais seguro que o nome)", 10, C.muted, FONT,
        UDim2.new(0, 16, 0, 29), UDim2.new(1, -190, 0, 14))
    local idBtn = button(idRow, tostring(player.UserId), C.accentDim, UDim2.new(0, 140, 0, 30),
        UDim2.new(1, -156, 0.5, -15), 11)
    stroke(idBtn, C.accent)
    idBtn.MouseButton1Click:Connect(function()
        if typeof(setclipboard) == "function" then pcall(setclipboard, tostring(player.UserId)) end
        idBtn.Text = "Copiado!"
        task.delay(1.5, function() idBtn.Text = tostring(player.UserId) end)
    end)

    local keyRow = panel(cfg, 54)
    label(keyRow, "Tecla do menu", 12, C.text, FONTB, UDim2.new(0, 16, 0, 10), UDim2.new(1, -190, 0, 16))
    label(keyRow, "Clique e aperte a nova tecla (Esc cancela)", 10, C.muted, FONT,
        UDim2.new(0, 16, 0, 29), UDim2.new(1, -190, 0, 14))
    local keyBtn = button(keyRow, CONFIG.MENU_KEY, C.accentDim, UDim2.new(0, 140, 0, 30), UDim2.new(1, -156, 0.5, -15))
    stroke(keyBtn, C.accent)
    keyBtn.MouseButton1Click:Connect(function()
        if capturingKey then return end
        capturingKey = true
        keyBtn.Text = "Aperte uma tecla..."
        local conn
        conn = UserInputService.InputBegan:Connect(function(input)
            if input.UserInputType ~= Enum.UserInputType.Keyboard then return end
            conn:Disconnect()
            if input.KeyCode ~= Enum.KeyCode.Escape and input.KeyCode ~= Enum.KeyCode.Unknown then
                CONFIG.MENU_KEY = input.KeyCode.Name
                saveSettings()
            end
            keyBtn.Text = CONFIG.MENU_KEY
            task.defer(function() capturingKey = false end) -- evita abrir/fechar o menu na mesma tecla
        end)
    end)

    local killRow = panel(cfg, 54)
    label(killRow, "Matar script", 12, C.text, FONTB, UDim2.new(0, 16, 0, 10), UDim2.new(1, -190, 0, 16))
    label(killRow, "Desliga tudo e remove o menu (útil para testar)", 10, C.muted, FONT,
        UDim2.new(0, 16, 0, 29), UDim2.new(1, -190, 0, 14))
    local killBtn = button(killRow, "Matar script", C.blood, UDim2.new(0, 140, 0, 30), UDim2.new(1, -156, 0.5, -15))
    stroke(killBtn, C.accent)
    killBtn.MouseButton1Click:Connect(killScript)

    ------------------------------------------------------------
    -- NAVEGAÇÃO + BUSCA
    ------------------------------------------------------------
    local res = newPage("results")

    showPage = function(key)
        for k, p in pairs(pages) do p.Visible = (k == key) end
        if key ~= "results" then currentPage = key end
        for k, nb in pairs(navButtons) do
            local active = (k == key) or (key == "servers" and k == "home")
            nb.btn.BackgroundTransparency = active and 0.35 or 1
            nb.stroke.Enabled = active
            nb.lbl.TextColor3 = active and C.text or C.muted
        end
    end

    local navList = new("Frame", { BackgroundTransparency = 1, Position = UDim2.new(0, 8, 0, 32),
        Size = UDim2.new(1, -16, 0, 200) }, side)
    new("UIListLayout", { Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder }, navList)

    for i, def in ipairs({ { "home", "Início" }, { "rovibes", CONFIG.GAME_TAB_NAME }, { "stalk", "Stalk" },
        { "movement", "Movement" }, { "config", "Configurações" } }) do
        local isGame = (def[1] == "rovibes")
        local b = new("TextButton", { Text = "", AutoButtonColor = false, BackgroundTransparency = 1,
            BackgroundColor3 = C.accentDim, BorderSizePixel = 0, Size = UDim2.new(1, 0, 0, 34),
            LayoutOrder = i, Visible = not isGame }, navList)
        round(b, 9)
        local st = stroke(b, C.accent)
        st.Enabled = false
        local textX = 14
        if isGame then
            textX = 38
            table.insert(rovibesOnly, b)
            round(new("ImageLabel", { Size = UDim2.new(0, 20, 0, 20), Position = UDim2.new(0, 10, 0.5, -10),
                BackgroundColor3 = C.panel2, BorderSizePixel = 0, Image = gameIcon }, b), 5)
        end
        navButtons[def[1]] = { btn = b, stroke = st,
            lbl = label(b, def[2], 12, C.muted, FONTB, UDim2.new(0, textX, 0, 0), UDim2.new(1, -(textX + 6), 1, 0)) }
        b.MouseButton1Click:Connect(function()
            searchBox.Text = ""
            showPage(def[1])
        end)
    end

    local features = {
        { "Auto ao morrer",          "Executa sozinho quando você morre",  "rovibes" },
        { "Clique na tela",          "Clique de mouse para abrir o item",  "rovibes" },
        { "Ativar agora",            "Executa sem precisar morrer",        "rovibes" },
        { "Nickname alvo",           "Jogador a ser copiado",              "rovibes" },
        { "Verificar usuário",       "Confere se o nome existe",           "rovibes" },
        { "Nicks favoritos",         "Salvar e usar nicks rapidamente",    "rovibes" },
        { "Nome do item",            "Tool que será equipado",             "config" },
        { "Texto do botão",          "Botão de confirmar",                 "config" },
        { "Tempo após equipar",      "Espera antes de ativar o item",      "config" },
        { "Tempo limite",            "Espera pela caixa de texto",         "config" },
        { "Intervalo de tentativas", "Tempo entre cliques",                "config" },
        { "Tecla do menu",           "Muda a tecla que abre o menu",       "config" },
        { "Matar script",            "Desliga tudo e remove o menu",       "config" },
        { "Mostrar tags",            "Tag acima da cabeça (PC/celular)",   "config" },
        { "Aparecer p/ outros",      "Avisa que você usa o script",        "config" },
        { "Forçar aba Rovibes",      "Mostra a aba mesmo sem detectar",    "config" },
        { "URL de presença",         "Servidor que compartilha as tags",   "config" },
        { "Seu UserId",              "ID para a lista de donos",           "config" },
        { "Copiar servidor",         "Copia o JobId do servidor",          "home" },
        { "Servidores",              "Lista de servidores, ping e rejoin", "servers" },
        { "Rejoin",                  "Entrar de novo no servidor",         "servers" },
        { "Stalk",                   "Lista de jogadores no servidor",     "stalk" },
        { "Click TP",                "Teleporta até onde você clicar",     "movement" },
        { "Exigir CTRL",             "Só teleporta com CTRL apertado",     "movement" },
        { "Anti AFK",                "Evita ser kickado por ficar parado", "movement" },
        { "Altura do teleporte",     "Metros acima do ponto clicado",      "movement" },
        { "Walk Speed",              "Escolhe a velocidade de caminhada",  "movement" },
        { "Skin ao dar /re",         "Recoloca a skin depois do /re",      "rovibes", "avatar" },
        { "Anti Fling",              "Bloqueia fling de outros jogadores", "rovibes", "prot" },
        { "Anti Algema",             "Dá /re quando você é algemado",      "rovibes", "prot" },
        { "Palavras da algema",      "Ajusta a detecção de algema",        "rovibes", "prot" },
    }

    local function rebuildResults(q)
        for _, ch in ipairs(res:GetChildren()) do
            if not (ch:IsA("UIPadding") or ch:IsA("UIListLayout")) then ch:Destroy() end
        end
        local title = ordered(new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 40) }, res))
        label(title, "Resultados", 20, C.text, FONTB, nil, UDim2.new(1, 0, 0, 24))
        label(title, ('Busca por "%s"'):format(q), 10, C.muted, FONT, UDim2.new(0, 0, 0, 26), UDim2.new(1, 0, 0, 12))

        local found = 0
        for _, f in ipairs(features) do
            if (f[3] ~= "rovibes" or isRovibes)
                and (f[1]:lower():find(q, 1, true) or f[2]:lower():find(q, 1, true)) then
                found += 1
                local b = ordered(new("TextButton", { Text = "", AutoButtonColor = true, BackgroundColor3 = C.panel,
                    Size = UDim2.new(1, 0, 0, 46), BorderSizePixel = 0 }, res))
                round(b, 10); stroke(b)
                label(b, f[1], 12, C.text, FONTB, UDim2.new(0, 14, 0, 8), UDim2.new(1, -100, 0, 16))
                label(b, f[2], 10, C.muted, FONT, UDim2.new(0, 14, 0, 26), UDim2.new(1, -100, 0, 14))
                label(b, "Abrir >", 10, C.accent, FONTB, UDim2.new(1, -70, 0.5, -7), UDim2.new(0, 56, 0, 14), RIGHT)
                b.MouseButton1Click:Connect(function()
                    searchBox.Text = ""
                    openPage(f[3])
                    if f[4] then setRvSub(f[4]) end
                end)
            end
        end
        if found == 0 then
            ordered(label(res, "Nenhuma função encontrada.", 11, C.muted, FONT, nil, UDim2.new(1, 0, 0, 30)))
        end
    end

    searchBox:GetPropertyChangedSignal("Text"):Connect(function()
        local q = searchBox.Text:lower():gsub("^%s+", ""):gsub("%s+$", "")
        if q == "" then
            showPage(currentPage)
        else
            rebuildResults(q)
            showPage("results")
        end
    end)

    ------------------------------------------------------------
    -- STATUS, FPS/PING, JANELA
    ------------------------------------------------------------
    statusHook = function(msg, isWarn)
        msg = tostring(msg):gsub("^%[AutoCopy%]%s*", "")
        for _, l in ipairs(logLabels) do
            l.Text = msg
            l.TextColor3 = isWarn and C.bad or C.ok
        end
    end

    local frames, last = 0, os.clock()
    on(RunService.RenderStepped, function()
        frames += 1
        local t = os.clock()
        if t - last < 0.5 then return end
        local fps = math.floor(frames / (t - last) + 0.5)
        frames, last = 0, t
        local ping = "--"
        pcall(function() ping = tostring(math.floor(Stats.Network.ServerStatsItem["Data Ping"]:GetValue())) end)
        fpsLabel.Text = ("FPS %d   %s ms"):format(fps, ping)
    end)

    -- arrastar pelo header
    local dragging, dragStart, startPos
    header.InputBegan:Connect(function(input)
        if isPointer(input) then dragging, dragStart, startPos = true, input.Position, main.Position end
    end)
    on(UserInputService.InputChanged, function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch) then
            local d = input.Position - dragStart
            main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X,
                startPos.Y.Scale, startPos.Y.Offset + d.Y)
        end
    end)
    on(UserInputService.InputEnded, function(input)
        if isPointer(input) then dragging = false end
    end)
    on(UserInputService.InputBegan, function(input, processed)
        if not processed and not capturingKey and input.KeyCode.Name == CONFIG.MENU_KEY then
            main.Visible = not main.Visible
        end
    end)

    drips(main, 54, 5, 14, 5, 42) -- gotas por cima do conteúdo (não bloqueiam cliques)
    showPage("home")

    -- mostra/esconde o que é exclusivo do Ro-vibes (roda de novo quando a detecção termina)
    local function applyGame()
        if not alive then return end
        for _, o in ipairs(rovibesOnly) do o.Visible = isRovibes end
        if gameInfo.ready then
            local name = gameInfo.name or "Jogo atual"
            gameName.Text, rvName.Text = name, name
        end
        gameInfoLbl.Text = ("%s | PlaceId %d | GameId %d | Rovibes: %s"):format(
            gameInfo.name or "carregando...", game.PlaceId, game.GameId, isRovibes and "sim" or "não")
        renderPlayers()
        if not isRovibes and currentPage == "rovibes" then showPage("home") end
    end
    onGameReady = applyGame
    applyGame()
end

buildMenu()
print("[AutoCopy] Ativo. Nick alvo: " .. CONFIG.TARGET_NICK)
