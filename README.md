-- s.a.b king com GUI do Admin Spammer
-- se tu que pegou a source e ta se achando o fodao
-- isso aqui é open source so pra avisar 👍


    repeat
        task.wait()
    until game and game.IsLoaded and game:IsLoaded()
    
    local Players = game:GetService("Players")
    local ReplicatedStorage = game:GetService("ReplicatedStorage")
    local StarterGui = game:GetService("StarterGui")
    local CoreGui = game:GetService("CoreGui")
    local TweenService = game:GetService("TweenService")
    local UserInputService = game:GetService("UserInputService")
    
    local LocalPlayer = Players.LocalPlayer
    local notifications = true

	local notifications = true

-- Adicionar esta função aqui:
local function notify(title, text, duration)
    if not notifications then return end
    
    pcall(function()
        StarterGui:SetCore("SendNotification", {
            Title = title,
            Text = text,
            Duration = duration or 3
        })
    end)
end
    -- Comandos divididos em duas ondas
local firstWave = {"rocket", "balloon"}
local secondWave = {"jumpscare", "morph", "inverse"}

-- Tempos de cooldown para cada comando (em segundos)
local cooldowns = {
    rocket = 120,
    balloon = 30,
    jumpscare = 60,
    morph = 60,
    inverse = 60
}

-- Armazenar status dos comandos
local commandStatus = {}
for _, cmd in ipairs(firstWave) do
    commandStatus[cmd] = {ready = true, timeLeft = 0}
end
for _, cmd in ipairs(secondWave) do
    commandStatus[cmd] = {ready = true, timeLeft = 0}
end
    
    local MINIMIZE_KEY = Enum.KeyCode.K
    
    --------------------------------------------------
    -- NOTIFICAÇÃO
    --------------------------------------------------

    --------------------------------------------------
    -- BUSCAR REMOTE
    --------------------------------------------------
    
    local function findRemote(timeout)
        if not timeout then timeout = 6 end
        local startTime = os.clock()
        local Packages = ReplicatedStorage:FindFirstChild("Packages")
        
        while true do
            if not Packages then
                if timeout >= os.clock() - startTime then
                    task.wait(0.1)
                    Packages = ReplicatedStorage:FindFirstChild("Packages")
                else
                    return nil
                end
            else
                local Net = Packages:FindFirstChild("Net")
                while true do
                    if not Net then
                        if timeout < os.clock() - startTime then
                            return nil
                        else
                            task.wait(0.1)
                            Net = Packages:FindFirstChild("Net")
                        end
                    else
if RE then
    local APS = RE:FindFirstChild("AdminPanelService")
    if APS then
        local Remote = APS:FindFirstChild("ExecuteCommand")
        if Remote then
            return Remote
        end
    end
end

                        local endTime = startTime + timeout
                        
                        while not Remote and os.clock() < endTime do
                            task.wait(0.1)
                            local newNet = Packages:FindFirstChild("Net")
                            if newNet then
                                Remote = newNet:FindFirstChild("RE/AdminPanelService/ExecuteCommand")
                            end
                        end
                        return Remote
                    end
                end
            end
        end
    end
    
    local RemoteEvent
local remoteReady = false

task.spawn(function()
    while true do
        local r = findRemote(10)
        if r and r:IsA("RemoteEvent") then
            RemoteEvent = r
            remoteReady = true
            break
        end
        task.wait(0.5)
    end
end)

    
    --------------------------------------------------
    -- FUNÇÃO DE SPAM
    --------------------------------------------------
    
    local function spamPlayer(player)
    if not remoteReady then
        return
    end
    
    if player and player.Parent == Players then
        task.spawn(function()
            -- Primeira onda: rocket, balloon
            for _, cmd in ipairs(firstWave) do
                if commandStatus[cmd].ready then
                    if RemoteEvent then
    pcall(function()
        RemoteEvent:FireServer(player, cmd)
    end)
end

                    commandStatus[cmd].ready = false
                    commandStatus[cmd].timeLeft = cooldowns[cmd]
                end
            end
            
            -- Espera 1 segundo
            task.wait(1)
            
            -- Segunda onda: jumpscare, morph, inverse
            for _, cmd in ipairs(secondWave) do
                if commandStatus[cmd].ready then
                    pcall(function()
                        RemoteEvent:FireServer(player, cmd)
                    end)
                    commandStatus[cmd].ready = false
                    commandStatus[cmd].timeLeft = cooldowns[cmd]
                end
            end
            
            notify("Sent", string.format("→ %s (5 cmds)", player.Name), 2)
        end)
    end
end            
    --------------------------------------------------
    -- CRIAR GUI (ESTILO ADMIN SPAMMER - LADO DIREITO)
    --------------------------------------------------
    
    local gui = Instance.new("ScreenGui")
    gui.Name = "xd_spam_gui"
    gui.ResetOnSpawn = false
    gui.IgnoreGuiInset = true
    gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    gui.Parent = CoreGui:FindFirstChildOfClass("ScreenGui") and CoreGui or LocalPlayer:FindFirstChildOfClass("PlayerGui") or CoreGui
    
    local main = Instance.new("Frame")
    main.Name = "Root"
    main.Size = UDim2.new(0, 330, 0, 540)  -- Aumentado para caber o cooldown display
    main.Position = UDim2.new(1, -600, 0.4, 0)  -- LADO DIREITO
    main.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
    main.BorderSizePixel = 0
    main.Active = true
    main.Draggable = true
    main.Parent = gui
    
    local mainCorner = Instance.new("UICorner")
    mainCorner.CornerRadius = UDim.new(0, 16)
    mainCorner.Parent = main
    
	main.Parent = gui

-- TWEEN SIMPLES - GUI CRESCE NO LUGAR
main.AnchorPoint = Vector2.new(0, 0)  -- IMPORTANTE: cresce do canto superior esquerdo
main.Size = UDim2.new(0, 66, 0, 108)  -- Começa pequena
main.Position = UDim2.new(1, -600, 0.4, 0)  -- Posição fixa

local tween = TweenService:Create(
    main,
    TweenInfo.new(0.5, Enum.EasingStyle.Quart, Enum.EasingDirection.Out),
    {Size = UDim2.new(0, 330, 0, 540)}  -- Só anima o SIZE, posição fica parada
)
tween:Play()
    --------------------------------------------------
    -- HEADER
    --------------------------------------------------
    
    local header = Instance.new("TextLabel")
    header.Size = UDim2.new(1, -50, 0, 50)
    header.Position = UDim2.new(0, 12, 0, 0)
    header.BackgroundTransparency = 1
    header.Text = "S.a.B King Admin Spammer"
    header.Font = Enum.Font.GothamBold
    header.TextSize = 22
    header.TextColor3 = Color3.new(1, 1, 1)
    header.TextXAlignment = Enum.TextXAlignment.Left
    header.Parent = main
    
    -- MINIMIZE BUTTON
    local minimizeBtn = Instance.new("TextButton")
    minimizeBtn.Size = UDim2.new(0, 30, 0, 30)
    minimizeBtn.Position = UDim2.new(1, -40, 0, 10)
    minimizeBtn.Text = "-"
    minimizeBtn.Font = Enum.Font.GothamBold
    minimizeBtn.TextSize = 22
    minimizeBtn.TextColor3 = Color3.new(1, 1, 1)
    minimizeBtn.BackgroundColor3 = Color3.fromRGB(45, 45, 60)
    minimizeBtn.AutoButtonColor = false
    minimizeBtn.Parent = main
    
    local minBtnCorner = Instance.new("UICorner")
    minBtnCorner.CornerRadius = UDim.new(1, 0)
    minBtnCorner.Parent = minimizeBtn
    
	-- RODAPÉ COM DISCORD
local footer = Instance.new("TextLabel")
footer.Size = UDim2.new(1, -50, 0, 16)
footer.Position = UDim2.new(0, 60, 0, 37)  -- Logo abaixo do título
footer.BackgroundTransparency = 1
footer.Text = "Discord para suporte: tiodaesfiha_79813"
footer.Font = Enum.Font.Gotham
footer.TextSize = 11
footer.TextColor3 = Color3.fromRGB(180, 180, 180)  -- Cinza claro
footer.TextXAlignment = Enum.TextXAlignment.Left
footer.Parent = main

    --------------------------------------------------
    -- CONTENT
    --------------------------------------------------
    
    local content = Instance.new("Frame")
    content.Position = UDim2.new(0, 0, 0, 50)
    content.Size = UDim2.new(1, 0, 1, -50)
    content.BackgroundTransparency = 1
    content.Visible = true
    content.Parent = main
    
    --------------------------------------------------
    -- MINIMIZE LOGIC
    --------------------------------------------------
    local cooldownFrame

    local minimized = false
    
    local function minimize()
    minimized = true
    content.Visible = false
    if cooldownFrame then cooldownFrame.Visible = false end
    TweenService:Create(main, TweenInfo.new(0.25), {
        Size = UDim2.new(0, 330, 0, 50)
    }):Play()
end
    
    local function restore()
    minimized = false
    content.Visible = true
    if cooldownFrame then cooldownFrame.Visible = true end
    TweenService:Create(main, TweenInfo.new(0.25), {
        Size = UDim2.new(0, 330, 0, 540)
    }):Play()
end
    
    local function toggleMinimize()
        if minimized then restore() else minimize() end
    end
    
    minimizeBtn.Activated:Connect(toggleMinimize)
    
    UserInputService.InputBegan:Connect(function(input, gpe)
        if gpe then return end
        if input.KeyCode == MINIMIZE_KEY then
            toggleMinimize()
        end
    end)
    
    --------------------------------------------------
    -- SEARCH
    --------------------------------------------------
    
    local search = Instance.new("TextBox")
    search.Size = UDim2.new(1, -24, 0, 34)
    search.Position = UDim2.new(0, 12, 0, 10)
    search.BackgroundColor3 = Color3.fromRGB(28, 28, 36)
    search.TextColor3 = Color3.fromRGB(255, 255, 255)
    search.Font = Enum.Font.Gotham
    search.TextSize = 14
    search.Text = ""
    search.PlaceholderText = "Search player..."
    search.ClearTextOnFocus = false
    search.Parent = content
    
    local searchCorner = Instance.new("UICorner")
    searchCorner.CornerRadius = UDim.new(0, 10)
    searchCorner.Parent = search
    
    --------------------------------------------------
    -- LIST
    --------------------------------------------------
    
    local list = Instance.new("ScrollingFrame")
    list.Position = UDim2.new(0, 12, 0, 54)
    list.Size = UDim2.new(1, -24, 1, -64)
    list.AutomaticCanvasSize = Enum.AutomaticSize.Y
    list.BackgroundTransparency = 1
    list.ScrollBarImageTransparency = 0.7
    list.BorderSizePixel = 0
    list.ScrollBarThickness = 6
    list.Parent = content
    
    local layout = Instance.new("UIListLayout")
    layout.Padding = UDim.new(0, 8)
    layout.SortOrder = Enum.SortOrder.LayoutOrder
    layout.Parent = list
    

	--------------------------------------------------
-- COOLDOWN DISPLAY
--------------------------------------------------

cooldownFrame = Instance.new("Frame")
cooldownFrame.Name = "CooldownDisplay"
cooldownFrame.Position = UDim2.new(0, 12, 1, -100)
cooldownFrame.Size = UDim2.new(1, -24, 0, 90)  -- Altura ajustada para 3 linhas
cooldownFrame.BackgroundColor3 = Color3.fromRGB(28, 28, 36)
cooldownFrame.Parent = main

local cooldownCorner = Instance.new("UICorner")
cooldownCorner.CornerRadius = UDim.new(0, 10)
cooldownCorner.Parent = cooldownFrame

local cooldownGrid = Instance.new("UIGridLayout")
cooldownGrid.CellSize = UDim2.new(0.5, -4, 0, 24)  -- 50% da largura para 2 colunas
cooldownGrid.CellPadding = UDim2.new(0, 4, 0, 4)
cooldownGrid.FillDirection = Enum.FillDirection.Horizontal  -- Preenche horizontalmente
cooldownGrid.HorizontalAlignment = Enum.HorizontalAlignment.Left
cooldownGrid.SortOrder = Enum.SortOrder.LayoutOrder
cooldownGrid.Parent = cooldownFrame

local cooldownPadding = Instance.new("UIPadding")
cooldownPadding.PaddingTop = UDim.new(0, 6)
cooldownPadding.PaddingLeft = UDim.new(0, 6)
cooldownPadding.PaddingRight = UDim.new(0, 6)
cooldownPadding.PaddingBottom = UDim.new(0, 6)
cooldownPadding.Parent = cooldownFrame

-- Criar botões de status para cada comando
local statusButtons = {}

local function createStatusButton(cmdName)
    -- Se for morph, cria container para centralizar
    local parent = cooldownFrame
    local container
    
    if cmdName == "morph" then
        container = Instance.new("Frame")
        container.Name = "MorphContainer"
        container.BackgroundTransparency = 1
        container.Parent = cooldownFrame
        parent = container
    end
    
    local btn = Instance.new("TextButton")
    btn.Name = cmdName
    btn.Text = cmdName .. ": Ready"
    btn.Font = Enum.Font.Gotham
    btn.TextSize = 13
    btn.TextColor3 = Color3.new(1, 1, 1)
    btn.BackgroundColor3 = Color3.fromRGB(34, 139, 34)
    btn.AutoButtonColor = false
    btn.Parent = parent
    
    -- Se for morph, ajusta tudo
    if cmdName == "morph" then
        btn.Size = UDim2.new(1.3, 0, 1, 0)  -- Botão maior
        btn.Position = UDim2.new(0.35, 0, 0, 0)  -- Move pra direita
        btn.TextXAlignment = Enum.TextXAlignment.Center  -- Texto no centro
    else
        btn.TextXAlignment = Enum.TextXAlignment.Left  -- Outros à esquerda
    end
    
    local btnCorner = Instance.new("UICorner")
    btnCorner.CornerRadius = UDim.new(0, 6)
    btnCorner.Parent = btn
    
    -- Padding só para botões normais
    if cmdName ~= "morph" then
        local btnPadding = Instance.new("UIPadding")
        btnPadding.PaddingLeft = UDim.new(0, 6)
        btnPadding.Parent = btn
    end
    
    statusButtons[cmdName] = btn
    return container or btn
end

-- Criar botões para todos os comandos com ordem específica
-- Layout desejado:
-- Coluna 1 (esquerda):  rocket, balloon, morph
-- Coluna 2 (direita):   inverse, jumpscare

local commandOrder = {
    rocket = 1,      -- Coluna 1, linha 1
    inverse = 2,     -- Coluna 2, linha 1
    balloon = 3,     -- Coluna 1, linha 2
    jumpscare = 4,   -- Coluna 2, linha 2
    morph = 5        -- Coluna 1, linha 3
}

local allCommands = {}
for _, cmd in ipairs(firstWave) do table.insert(allCommands, cmd) end
for _, cmd in ipairs(secondWave) do table.insert(allCommands, cmd) end

for _, cmd in ipairs(allCommands) do
    local btn = createStatusButton(cmd)
    btn.LayoutOrder = commandOrder[cmd] or 999
end
-- Sistema de atualização de cooldown
task.spawn(function()
    while true do
        task.wait(1)
        
        for cmd, status in pairs(commandStatus) do
            if not status.ready and status.timeLeft > 0 then
                status.timeLeft = status.timeLeft - 1
                
                -- Atualizar visual
                if statusButtons[cmd] then
                    statusButtons[cmd].Text = cmd .. ": " .. status.timeLeft .. "s"
                    statusButtons[cmd].BackgroundColor3 = Color3.fromRGB(220, 53, 69) -- Vermelho
                end
                
                -- Voltar ao estado ready
                if status.timeLeft <= 0 then
                    status.ready = true
                    if statusButtons[cmd] then
                        statusButtons[cmd].Text = cmd .. ": Ready"
                        statusButtons[cmd].BackgroundColor3 = Color3.fromRGB(34, 139, 34) -- Verde
                    end
                end
            end
        end
    end
end)
    --------------------------------------------------
    -- PLAYER BUTTONS
    --------------------------------------------------
    
    local buttons = {}
    
    local function getDisplayName(player)
        local displayName = player.DisplayName or ""
        if displayName == "" or displayName == player.Name then
            return "@" .. player.Name
        else
            return string.format("%s  (@%s)", displayName, player.Name)
        end
    end
    
    local function addPlayer(player)
        if player == LocalPlayer then return end
        
        local btn = Instance.new("TextButton")
        btn.Name = "P_" .. player.UserId
        btn.Size = UDim2.new(1, 0, 0, 38)
        btn.Text = player.Name
        btn.Font = Enum.Font.Gotham
        btn.TextSize = 14
        btn.TextColor3 = Color3.new(1, 1, 1)
        btn.BackgroundColor3 = Color3.fromRGB(42, 42, 55)
        btn.AutoButtonColor = false
        btn.TextXAlignment = Enum.TextXAlignment.Left
        btn.Text = "  " .. getDisplayName(player)
        btn.Parent = list
        
        local btnCorner = Instance.new("UICorner")
        btnCorner.CornerRadius = UDim.new(0, 10)
        btnCorner.Parent = btn
        
        -- HOVER EFFECTS
        btn.MouseEnter:Connect(function()
            btn.BackgroundColor3 = Color3.fromRGB(75, 75, 100)
        end)
        
        btn.MouseLeave:Connect(function()
            btn.BackgroundColor3 = Color3.fromRGB(42, 42, 55)
        end)
        
        -- CLICK = SPAM
        btn.Activated:Connect(function()
            btn.BackgroundColor3 = Color3.fromRGB(100, 100, 130)
            spamPlayer(player)
            task.delay(0.25, function()
                if btn and btn.Parent then
                    btn.BackgroundColor3 = Color3.fromRGB(42, 42, 55)
                end
            end)
        end)
        
        buttons[player] = btn
    end
    
    local function removePlayer(player)
        if buttons[player] then
            buttons[player]:Destroy()
            buttons[player] = nil
        end
    end
    
    local function refreshList()
        for _, btn in pairs(buttons) do
            btn:Destroy()
        end
        buttons = {}
        
        local playerList = {}
        for _, player in ipairs(Players:GetPlayers()) do
            if player ~= LocalPlayer then
                table.insert(playerList, player)
            end
        end
        
        table.sort(playerList, function(a, b)
            return a.Name:lower() < b.Name:lower()
        end)
        
        for _, player in ipairs(playerList) do
            addPlayer(player)
        end
    end
    
    --------------------------------------------------
    -- SEARCH FILTER
    --------------------------------------------------
    
    search:GetPropertyChangedSignal("Text"):Connect(function()
        for player, btn in pairs(buttons) do
            local searchText = search.Text:lower()
            local playerName = player.Name:lower()
            btn.Visible = playerName:find(searchText) ~= nil
        end
    end)
    
    --------------------------------------------------
    -- PLAYER EVENTS
    --------------------------------------------------
    
    for _, player in ipairs(Players:GetPlayers()) do
        addPlayer(player)
    end
    
    Players.PlayerAdded:Connect(addPlayer)
    Players.PlayerRemoving:Connect(removePlayer)
