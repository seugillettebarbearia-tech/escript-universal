# escript-universal
-- ============================================
-- UNIVERSAL SILENT AIM by AWERIES
-- VERSÃO DEFINITIVA COMPLETA
-- ============================================

local jogador = game.Players.LocalPlayer
local mouse = jogador:GetMouse()
local camera = workspace.CurrentCamera
local runService = game:GetService("RunService")
local userInputService = game:GetService("UserInputService")

-- ========== VARIÁVEIS GLOBAIS ==========
local aimbotAtivo = false
local silentAtivo = false
local espAtivo = false
local espVida = true
local espEsqueleto = true
local espBox = true
local espLine = false
local noClipAtivo = false
local flyAtivo = false
local infiniteJumpAtivo = false
local noRecoilAtivo = false
local godModeAtivo = false
local invisivelAtivo = false
local godModeLoop = nil
local noClipConnection = nil
local noClipStepped = nil
local velocidadeValor = 16
local velocidadeAtual = 16
local loopVelocidade = nil
local forcarVelocidade = true
local teamCheckAtivo = false
local hitPartSelecionado = "Head"
local smoothness = 0.3
local maxDistance = 1000
local espDistance = 1000
local streamerMode = false
local painelCor = Color3.fromRGB(205, 35, 185)
local painelVisivel = true
local mouseLiberado = false
local mouseLockConnection = nil
local transparenciasSalvas = {}

-- ========== ESTADO DOS TOGGLES ==========
local estadoToggles = {
    aimbot = false,
    silent = false,
    esp = false,
    espVida = true,
    espEsqueleto = true,
    espBox = true,
    espLine = false,
    teamCheck = false,
    noClip = false,
    fly = false,
    infiniteJump = false,
    noRecoil = false,
    godMode = false,
    invisivel = false,
    fov = false,
    fovVisible = true,
    streamerMode = false
}

-- ========== VARIÁVEIS PARA FLY ==========
local flySpeed = 50
local flyBodyVelocity = nil
local flyBodyGyro = nil
local flying = false

-- ========== VARIÁVEIS PARA FOV ==========
local fovAtivo = false
local fovRadius = 180
local fovVisible = true
local fovColor = Color3.fromRGB(255, 255, 255)
local fovCircle = nil
local fovRenderConnection = nil

-- ========== VARIÁVEL PARA SILENT AIM ==========
local silentConnection = nil
local aimbotConnection = nil

-- ========== VARIÁVEIS DO ESP DRAWING ==========
local espDrawings = {}
local espRenderConnection = nil

-- ============================================================
-- ========== CRIAÇÃO DA GUI ==========
-- ============================================================

local gui = Instance.new("ScreenGui")
gui.Name = "MenuAweries"
gui.Parent = jogador.PlayerGui
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.Enabled = true
gui.ResetOnSpawn = false

local janela = Instance.new("Frame")
janela.Size = UDim2.new(0, 580, 0, 550)
janela.Position = UDim2.new(0.5, -290, 0.5, -275)
janela.BackgroundColor3 = Color3.fromRGB(20, 18, 24)
janela.Active = true
janela.Draggable = true
janela.Selectable = false
janela.Parent = gui

local cabecalho = Instance.new("Frame")
cabecalho.Size = UDim2.new(1, 0, 0, 35)
cabecalho.BackgroundColor3 = painelCor
cabecalho.Parent = janela

local titulo = Instance.new("TextLabel")
titulo.Size = UDim2.new(1,0,1,0)
titulo.Text = "LZ XITER"
titulo.TextColor3 = Color3.new(1,1,1)
titulo.BackgroundTransparency = 1
titulo.Font = Enum.Font.GothamBold
titulo.TextSize = 16
titulo.Parent = cabecalho

local botaoFecharCabecalho = Instance.new("TextButton")
botaoFecharCabecalho.Size = UDim2.new(0, 30, 0, 30)
botaoFecharCabecalho.Position = UDim2.new(1, -35, 0, 2)
botaoFecharCabecalho.Text = "✕"
botaoFecharCabecalho.TextColor3 = Color3.fromRGB(255, 255, 255)
botaoFecharCabecalho.BackgroundColor3 = Color3.fromRGB(180, 20, 20)
botaoFecharCabecalho.BorderSizePixel = 0
botaoFecharCabecalho.Font = Enum.Font.GothamBold
botaoFecharCabecalho.TextSize = 18
botaoFecharCabecalho.Parent = cabecalho
botaoFecharCabecalho.AutoButtonColor = false

local menuLateral = Instance.new("Frame")
menuLateral.Size = UDim2.new(0, 130, 1, -35)
menuLateral.Position = UDim2.new(0,0,0,35)
menuLateral.BackgroundColor3 = Color3.fromRGB(15, 13, 20)
menuLateral.Parent = janela

local areaConteudo = Instance.new("Frame")
areaConteudo.Size = UDim2.new(1, -130, 1, -35)
areaConteudo.Position = UDim2.new(0,130,0,35)
areaConteudo.BackgroundTransparency = 1
areaConteudo.Parent = janela

-- ============================================================
-- ========== FUNÇÕES UI ==========
-- ============================================================

local function limparConteudo()
    for _, v in pairs(areaConteudo:GetChildren()) do
        v:Destroy()
    end
end

function criarItemMenu(nome, ativo)
    local item = Instance.new("TextButton")
    item.Size = UDim2.new(1, -10, 0, 30)
    item.Position = UDim2.new(0,5,0,5 + (#menuLateral:GetChildren() * 32))
    item.BackgroundColor3 = ativo and Color3.fromRGB(90, 70, 220) or Color3.fromRGB(30, 25, 40)
    item.Text = nome
    item.TextColor3 = Color3.new(1,1,1)
    item.Font = Enum.Font.GothamBold
    item.TextSize = 14
    item.AutoLocalize = false
    item.Parent = menuLateral
    item.AutoButtonColor = false
    Instance.new("UICorner", item).CornerRadius = UDim.new(0,4)
    return item
end

function criarToggleSalvo(nome, posY, chaveEstado, funcao)
    local container = Instance.new("Frame")
    container.Size = UDim2.new(0.95, 0, 0, 30)
    container.Position = UDim2.new(0.025, 0, 0, posY)
    container.BackgroundTransparency = 1
    container.Parent = areaConteudo
    
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0.6, 0, 1, 0)
    label.Text = nome
    label.TextColor3 = Color3.fromRGB(200, 200, 200)
    label.BackgroundTransparency = 1
    label.Font = Enum.Font.Gotham
    label.TextSize = 13
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = container
    
    local botao = Instance.new("TextButton")
    botao.Size = UDim2.new(0.15, 0, 0.7, 0)
    botao.Position = UDim2.new(0.82, 0, 0.15, 0)
    botao.Font = Enum.Font.GothamBold
    botao.TextSize = 11
    botao.Parent = container
    botao.AutoButtonColor = false
    
    local ativo = estadoToggles[chaveEstado] or false
    
    if ativo then
        botao.Text = "ON"
        botao.TextColor3 = Color3.fromRGB(80, 255, 80)
        botao.BackgroundColor3 = Color3.fromRGB(20, 80, 20)
        botao.BorderColor3 = Color3.fromRGB(40, 160, 40)
    else
        botao.Text = "OFF"
        botao.TextColor3 = Color3.fromRGB(255, 80, 80)
        botao.BackgroundColor3 = Color3.fromRGB(40, 20, 20)
        botao.BorderColor3 = Color3.fromRGB(60, 30, 30)
    end
    
    botao.MouseButton1Click:Connect(function()
        ativo = not ativo
        if ativo then
            botao.Text = "ON"
            botao.TextColor3 = Color3.fromRGB(80, 255, 80)
            botao.BackgroundColor3 = Color3.fromRGB(20, 80, 20)
            botao.BorderColor3 = Color3.fromRGB(40, 160, 40)
        else
            botao.Text = "OFF"
            botao.TextColor3 = Color3.fromRGB(255, 80, 80)
            botao.BackgroundColor3 = Color3.fromRGB(40, 20, 20)
            botao.BorderColor3 = Color3.fromRGB(60, 30, 30)
        end
        estadoToggles[chaveEstado] = ativo
        funcao(ativo)
    end)
    
    return botao
end

function criarDropdown(nome, posY, opcoes, padrao, funcao)
    local container = Instance.new("Frame")
    container.Size = UDim2.new(0.95, 0, 0, 30)
    container.Position = UDim2.new(0.025, 0, 0, posY)
    container.BackgroundTransparency = 1
    container.Parent = areaConteudo
    
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0.4, 0, 1, 0)
    label.Text = nome
    label.TextColor3 = Color3.fromRGB(200, 200, 200)
    label.BackgroundTransparency = 1
    label.Font = Enum.Font.Gotham
    label.TextSize = 13
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = container
    
    local dropdownBtn = Instance.new("TextButton")
    dropdownBtn.Size = UDim2.new(0.4, 0, 0.7, 0)
    dropdownBtn.Position = UDim2.new(0.55, 0, 0.15, 0)
    dropdownBtn.Text = padrao or opcoes[1]
    dropdownBtn.TextColor3 = Color3.fromRGB(200, 200, 200)
    dropdownBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
    dropdownBtn.BorderSizePixel = 1
    dropdownBtn.BorderColor3 = Color3.fromRGB(50, 50, 70)
    dropdownBtn.Font = Enum.Font.Gotham
    dropdownBtn.TextSize = 12
    dropdownBtn.Parent = container
    dropdownBtn.AutoButtonColor = false
    
    local aberto = false
    local opcoesFrame = nil
    
    dropdownBtn.MouseButton1Click:Connect(function()
        aberto = not aberto
        if aberto then
            opcoesFrame = Instance.new("Frame")
            opcoesFrame.Size = UDim2.new(0.4, 0, 0, #opcoes * 24 + 4)
            opcoesFrame.Position = UDim2.new(0.55, 0, 0, 25)
            opcoesFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
            opcoesFrame.BorderSizePixel = 1
            opcoesFrame.BorderColor3 = Color3.fromRGB(50, 50, 70)
            opcoesFrame.Parent = container
            
            for i, opcao in pairs(opcoes) do
                local btn = Instance.new("TextButton")
                btn.Size = UDim2.new(1, 0, 0, 24)
                btn.Position = UDim2.new(0, 0, 0, (i-1) * 24)
                btn.Text = opcao
                btn.TextColor3 = Color3.fromRGB(200, 200, 200)
                btn.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
                btn.BorderSizePixel = 0
                btn.Font = Enum.Font.Gotham
                btn.TextSize = 12
                btn.Parent = opcoesFrame
                btn.AutoButtonColor = false
                
                btn.MouseButton1Click:Connect(function()
                    dropdownBtn.Text = opcao
                    funcao(opcao)
                    aberto = false
                    if opcoesFrame then
                        opcoesFrame:Destroy()
                        opcoesFrame = nil
                    end
                end)
            end
        else
            if opcoesFrame then
                opcoesFrame:Destroy()
                opcoesFrame = nil
            end
        end
    end)
end

function criarSlider(nome, posY, min, max, padrao, funcao)
    local container = Instance.new("Frame")
    container.Size = UDim2.new(0.95, 0, 0, 40)
    container.Position = UDim2.new(0.025, 0, 0, posY)
    container.BackgroundTransparency = 1
    container.Parent = areaConteudo
    
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0.5, 0, 0.4, 0)
    label.Text = nome
    label.TextColor3 = Color3.fromRGB(200, 200, 200)
    label.BackgroundTransparency = 1
    label.Font = Enum.Font.Gotham
    label.TextSize = 13
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = container
    
    local valorLabel = Instance.new("TextLabel")
    valorLabel.Size = UDim2.new(0.3, 0, 0.4, 0)
    valorLabel.Position = UDim2.new(0.65, 0, 0, 0)
    valorLabel.Text = tostring(padrao)
    valorLabel.TextColor3 = painelCor
    valorLabel.BackgroundTransparency = 1
    valorLabel.Font = Enum.Font.GothamBold
    valorLabel.TextSize = 13
    valorLabel.TextXAlignment = Enum.TextXAlignment.Right
    valorLabel.Parent = container
    
    local sliderBar = Instance.new("Frame")
    sliderBar.Size = UDim2.new(1, 0, 0.2, 0)
    sliderBar.Position = UDim2.new(0, 0, 0.6, 0)
    sliderBar.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
    sliderBar.BorderSizePixel = 0
    sliderBar.Parent = container
    
    local sliderFill = Instance.new("Frame")
    sliderFill.Size = UDim2.new((padrao - min) / (max - min), 0, 1, 0)
    sliderFill.BackgroundColor3 = painelCor
    sliderFill.BorderSizePixel = 0
    sliderFill.Parent = sliderBar
    
    local sliderBtn = Instance.new("TextButton")
    sliderBtn.Size = UDim2.new(0, 10, 0, 10)
    sliderBtn.Position = UDim2.new((padrao - min) / (max - min), -5, 0.5, -5)
    sliderBtn.BackgroundColor3 = painelCor
    sliderBtn.BorderSizePixel = 0
    sliderBtn.Text = ""
    sliderBtn.Parent = container
    sliderBtn.AutoButtonColor = false
    
    local dragging = false
    
    sliderBtn.MouseButton1Down:Connect(function()
        dragging = true
    end)
    
    userInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = false
        end
    end)
    
    runService.RenderStepped:Connect(function()
        if dragging then
            local mousePos = mouse.X
            local containerPos = container.AbsolutePosition.X
            local containerSize = container.AbsoluteSize.X
            local percent = math.clamp((mousePos - containerPos) / containerSize, 0, 1)
            local valor = math.floor(min + (max - min) * percent)
            sliderFill.Size = UDim2.new(percent, 0, 1, 0)
            sliderBtn.Position = UDim2.new(percent, -5, 0.5, -5)
            valorLabel.Text = tostring(valor)
            funcao(valor)
        end
    end)
end

-- ============================================================
-- ========== FOV ==========
-- ============================================================

function criarFOV()
    if fovCircle then fovCircle:Remove(); fovCircle = nil end
    if fovRenderConnection then fovRenderConnection:Disconnect(); fovRenderConnection = nil end
    if not fovAtivo or not fovVisible then return end
    
    fovCircle = Drawing.new("Circle")
    fovCircle.Radius = fovRadius
    fovCircle.Thickness = 3
    fovCircle.Filled = false
    fovCircle.Color = fovColor
    fovCircle.Transparency = 1
    fovCircle.Visible = true
    fovCircle.ZIndex = 10
    
    fovRenderConnection = runService.RenderStepped:Connect(function()
        if not fovAtivo or not fovVisible or not fovCircle then return end
        local viewportSize = camera.ViewportSize
        fovCircle.Position = Vector2.new(viewportSize.X / 2, viewportSize.Y / 2)
        if fovCircle.Radius ~= fovRadius then fovCircle.Radius = fovRadius end
        if fovCircle.Color ~= fovColor then fovCircle.Color = fovColor end
    end)
end

local function mudarCorFOV(cor) fovColor = cor; if fovAtivo then criarFOV() end end

-- ============================================================
-- ========== LIBERA MOUSE ==========
-- ============================================================

local function ativarLiberaMouse(estado)
    mouseLiberado = estado
    if estado then
        userInputService.MouseBehavior = Enum.MouseBehavior.Default
        userInputService.MouseIconEnabled = true
        jogador:SetMouseVisible(true)
        pcall(function() userInputService:SetMouseLock(false) end)
        if mouseLockConnection then mouseLockConnection:Disconnect(); mouseLockConnection = nil end
        mouseLockConnection = userInputService.InputBegan:Connect(function(input, gameProcessed)
            if mouseLiberado and input.UserInputType == Enum.UserInputType.MouseButton1 and gameProcessed then
                ativarLiberaMouse(false)
            end
        end)
    else
        userInputService.MouseBehavior = Enum.MouseBehavior.LockCenter
        userInputService.MouseIconEnabled = false
        jogador:SetMouseVisible(false)
        if mouseLockConnection then mouseLockConnection:Disconnect(); mouseLockConnection = nil end
    end
end

userInputService.InputBegan:Connect(function(input, gameProcessed)
    if input.KeyCode == Enum.KeyCode.LeftAlt or input.KeyCode == Enum.KeyCode.RightAlt then
        if not gameProcessed then ativarLiberaMouse(not mouseLiberado) end
    end
end)

-- ============================================================
-- ========== FUNÇÕES PRINCIPAIS ==========
-- ============================================================

function encontrarAlvo()
    local alvoMaisProximo = nil
    local menorDistancia = math.huge
    local posicaoPlayer = jogador.Character and jogador.Character:FindFirstChild("HumanoidRootPart")
    if not posicaoPlayer then return nil end
    
    for _, jogadorAlvo in pairs(game.Players:GetPlayers()) do
        if jogadorAlvo ~= jogador and jogadorAlvo.Character then
            local character = jogadorAlvo.Character
            local parte = character:FindFirstChild("HumanoidRootPart") or character:FindFirstChild("Torso") or character:FindFirstChild("Head")
            if parte then
                local distancia = (parte.Position - posicaoPlayer.Position).Magnitude
                if distancia > maxDistance then continue end
                local screenPos, onScreen = camera:WorldToViewportPoint(parte.Position)
                if onScreen and screenPos.X > 0 and screenPos.X < camera.ViewportSize.X and
                   screenPos.Y > 0 and screenPos.Y < camera.ViewportSize.Y then
                    if fovAtivo then
                        local centroX = camera.ViewportSize.X / 2
                        local centroY = camera.ViewportSize.Y / 2
                        local distanciaFOV = math.sqrt((screenPos.X - centroX)^2 + (screenPos.Y - centroY)^2)
                        if distanciaFOV > fovRadius then continue end
                    end
                    if distancia < menorDistancia then
                        menorDistancia = distancia
                        alvoMaisProximo = jogadorAlvo
                    end
                end
            end
        end
    end
    return alvoMaisProximo
end

-- ========== AIMBOT ==========
local function ativarAimbot(estado)
    aimbotAtivo = estado
    estadoToggles.aimbot = estado
    if aimbotConnection then aimbotConnection:Disconnect(); aimbotConnection = nil end
    if estado then
        aimbotConnection = runService.RenderStepped:Connect(function()
            if not aimbotAtivo then aimbotConnection:Disconnect(); aimbotConnection = nil; return end
            local alvo = encontrarAlvo()
            if alvo and alvo.Character then
                local parte = alvo.Character:FindFirstChild(hitPartSelecionado or "Head")
                if parte then
                    local posicao = parte.Position
                    local novaCFrame = CFrame.lookAt(camera.CFrame.Position, posicao)
                    camera.CFrame = camera.CFrame:Lerp(novaCFrame, smoothness)
                end
            end
        end)
    end
end

-- ========== SILENT AIM ==========
local function ativarSilent(estado)
    silentAtivo = estado
    estadoToggles.silent = estado
    if silentConnection then silentConnection:Disconnect(); silentConnection = nil end
    if estado then
        silentConnection = runService.RenderStepped:Connect(function()
            if not silentAtivo then return end
            local alvo = encontrarAlvo()
            if alvo and alvo.Character then
                local parte = alvo.Character:FindFirstChild(hitPartSelecionado or "Head")
                if parte then
                    _G.SilentAimTarget = alvo
                    _G.SilentAimPart = hitPartSelecionado
                end
            end
        end)
        
        local function hookTool(tool)
            if tool and tool:IsA("Tool") then
                tool.Activated:Connect(function()
                    if silentAtivo and _G.SilentAimTarget then
                        local alvo = _G.SilentAimTarget
                        if alvo and alvo.Character then
                            local parte = alvo.Character:FindFirstChild(hitPartSelecionado or "Head")
                            if parte then
                                tool.CFrame = CFrame.lookAt(tool.CFrame.Position, parte.Position)
                            end
                        end
                    end
                end)
            end
        end
        
        if jogador.Character then
            for _, tool in pairs(jogador.Character:GetChildren()) do
                if tool:IsA("Tool") then hookTool(tool) end
            end
        end
        jogador.CharacterAdded:Connect(function(char)
            wait(0.5)
            for _, tool in pairs(char:GetChildren()) do
                if tool:IsA("Tool") then hookTool(tool) end
            end
        end)
    else
        _G.SilentAimTarget = nil
        _G.SilentAimPart = nil
    end
end

-- ========== TEAM CHECK ==========
local function ativarTeamCheck(estado) teamCheckAtivo = estado; estadoToggles.teamCheck = estado end

-- ========== HIT PART ==========
local function mudarHitPart(valor) hitPartSelecionado = valor end

-- ========== SMOOTHNESS ==========
local function mudarSmoothness(valor) smoothness = valor / 100 end

-- ========== DISTÂNCIA ==========
local function mudarDistancia(valor) maxDistance = valor end

-- ========== DISTÂNCIA ESP ==========
local function mudarEspDistance(valor) espDistance = valor end

-- ========== TOGGLES DO ESP ==========
local function ativarEspVida(estado) espVida = estado; estadoToggles.espVida = estado end
local function ativarEspEsqueleto(estado) espEsqueleto = estado; estadoToggles.espEsqueleto = estado end
local function ativarEspBox(estado) espBox = estado; estadoToggles.espBox = estado end

-- ============================================================
-- ========== GOD MODE ULTRA RÁPIDO ==========
-- ============================================================

local function ativarGodMode(estado)
    godModeAtivo = estado
    estadoToggles.godMode = estado
    
    if godModeLoop then
        godModeLoop = nil
    end
    
    if estado then
        print("🛡️ ATIVANDO GOD MODE ULTRA RÁPIDO...")
        
        local char = jogador.Character
        if char then
            local humanoid = char:FindFirstChild("Humanoid")
            if humanoid then
                humanoid.MaxHealth = 9e9
                humanoid.Health = 9e9
                humanoid.BreakJointsOnDeath = false
                pcall(function()
                    humanoid:SetStateEnabled(Enum.HumanoidStateType.Dead, false)
                end)
            end
        end
        
        spawn(function()
            while godModeAtivo do
                wait(0.005)
                local char = jogador.Character
                if char then
                    local humanoid = char:FindFirstChild("Humanoid")
                    if humanoid then
                        humanoid.Health = 9e9
                        humanoid.BreakJointsOnDeath = false
                        pcall(function()
                            humanoid:SetStateEnabled(Enum.HumanoidStateType.Dead, false)
                        end)
                    end
                end
            end
        end)
        
        local renderConn = runService.RenderStepped:Connect(function()
            if not godModeAtivo then return end
            local char = jogador.Character
            if char then
                local humanoid = char:FindFirstChild("Humanoid")
                if humanoid then
                    humanoid.Health = 9e9
                    humanoid.BreakJointsOnDeath = false
                end
            end
        end)
        
        local heartbeatConn = runService.Heartbeat:Connect(function()
            if not godModeAtivo then return end
            local char = jogador.Character
            if char then
                local humanoid = char:FindFirstChild("Humanoid")
                if humanoid then
                    humanoid.Health = 9e9
                    humanoid.BreakJointsOnDeath = false
                end
            end
        end)
        
        local healthConn
        local function monitorarHumanoid(humanoid)
            if healthConn then
                healthConn:Disconnect()
            end
            healthConn = humanoid:GetPropertyChangedSignal("Health"):Connect(function()
                if godModeAtivo and humanoid and humanoid.Parent then
                    if humanoid.Health < humanoid.MaxHealth then
                        humanoid.Health = humanoid.MaxHealth
                    end
                    if humanoid.Health <= 0 then
                        humanoid.Health = humanoid.MaxHealth
                    end
                end
            end)
        end
        
        local char = jogador.Character
        if char then
            local humanoid = char:FindFirstChild("Humanoid")
            if humanoid then
                monitorarHumanoid(humanoid)
            end
        end
        
        local charAddedConn = jogador.CharacterAdded:Connect(function(char)
            wait(0.1)
            if godModeAtivo then
                local humanoid = char:FindFirstChild("Humanoid")
                if humanoid then
                    humanoid.MaxHealth = 9e9
                    humanoid.Health = 9e9
                    humanoid.BreakJointsOnDeath = false
                    pcall(function()
                        humanoid:SetStateEnabled(Enum.HumanoidStateType.Dead, false)
                    end)
                    monitorarHumanoid(humanoid)
                end
            end
        end)
        
        godModeLoop = {
            renderConn = renderConn,
            heartbeatConn = heartbeatConn,
            healthConn = healthConn,
            charAddedConn = charAddedConn
        }
        
        print("✅ GOD MODE ULTRA RÁPIDO ATIVADO!")
        
    else
        print("🛡️ DESATIVANDO GOD MODE...")
        
        local char = jogador.Character
        if char then
            local humanoid = char:FindFirstChild("Humanoid")
            if humanoid then
                humanoid.MaxHealth = 100
                humanoid.Health = 100
                humanoid.BreakJointsOnDeath = true
                pcall(function()
                    humanoid:SetStateEnabled(Enum.HumanoidStateType.Dead, true)
                end)
            end
        end
        
        if godModeLoop then
            for _, conn in pairs(godModeLoop) do
                pcall(function() conn:Disconnect() end)
            end
            godModeLoop = nil
        end
        
        print("❌ GOD MODE DESATIVADO")
    end
end

-- ============================================================
-- ========== INVISIBILIDADE DEFINITIVA ==========
-- ============================================================

local function ativarInvisivel(estado)
    invisivelAtivo = estado
    estadoToggles.invisivel = estado
    
    if estado then
        print("👻 ATIVANDO INVISIBILIDADE...")
        transparenciasSalvas = {}
        
        local function tornarInvisivel(char)
            if not char then return end
            
            local function processar(parte)
                if parte:IsA("BasePart") then
                    local key = tostring(parte)
                    if not transparenciasSalvas[key] then
                        transparenciasSalvas[key] = {
                            parte = parte,
                            transparencia = parte.Transparency
                        }
                    end
                    parte.Transparency = 1
                end
                for _, child in pairs(parte:GetChildren()) do
                    processar(child)
                end
            end
            
            for _, child in pairs(char:GetChildren()) do
                processar(child)
            end
        end
        
        local char = jogador.Character
        if char then
            tornarInvisivel(char)
        end
        
        jogador.CharacterAdded:Connect(function(char)
            wait(0.3)
            if invisivelAtivo then
                transparenciasSalvas = {}
                tornarInvisivel(char)
            end
        end)
        
        spawn(function()
            while invisivelAtivo do
                wait(0.2)
                local char = jogador.Character
                if char then
                    for _, child in pairs(char:GetChildren()) do
                        if child:IsA("BasePart") then
                            child.Transparency = 1
                        end
                        for _, sub in pairs(child:GetChildren()) do
                            if sub:IsA("BasePart") then
                                sub.Transparency = 1
                            end
                        end
                    end
                    for _, acessorio in pairs(char:GetChildren()) do
                        if acessorio:IsA("Accessory") then
                            local handle = acessorio:FindFirstChild("Handle")
                            if handle then
                                handle.Transparency = 1
                            end
                        end
                    end
                end
            end
        end)
        
        print("✅ INVISIBILIDADE ATIVADA!")
        
    else
        print("👻 DESATIVANDO INVISIBILIDADE...")
        
        for _, data in pairs(transparenciasSalvas) do
            pcall(function()
                if data.parte and data.parte.Parent then
                    data.parte.Transparency = data.transparencia
                end
            end)
        end
        transparenciasSalvas = {}
        
        local char = jogador.Character
        if char then
            for _, child in pairs(char:GetChildren()) do
                if child:IsA("BasePart") then
                    child.Transparency = 0
                end
                for _, sub in pairs(child:GetChildren()) do
                    if sub:IsA("BasePart") then
                        sub.Transparency = 0
                    end
                end
            end
            for _, acessorio in pairs(char:GetChildren()) do
                if acessorio:IsA("Accessory") then
                    local handle = acessorio:FindFirstChild("Handle")
                    if handle then
                        handle.Transparency = 0
                    end
                end
            end
            for _, clothing in pairs(char:GetChildren()) do
                if clothing:IsA("Shirt") or clothing:IsA("Pants") or clothing:IsA("ShirtGraphic") then
                    pcall(function()
                        clothing.Transparency = 0
                    end)
                end
            end
        end
        
        print("✅ VISIBILIDADE RESTAURADA!")
    end
end

-- ============================================================
-- ========== NOCLIP ULTRA ESTÁVEL ==========
-- ============================================================

local function ativarNoClip(estado)
    noClipAtivo = estado
    estadoToggles.noClip = estado
    
    -- Remove conexões antigas
    if noClipConnection then
        noClipConnection:Disconnect()
        noClipConnection = nil
    end
    if noClipStepped then
        noClipStepped:Disconnect()
        noClipStepped = nil
    end
    
    if estado then
        print("🧱 ATIVANDO NOCLIP ULTRA ESTÁVEL...")
        
        -- Função para aplicar NoClip
        local function aplicarNoClip()
            local char = jogador.Character
            if not char then return end
            
            -- Desativa colisão de TUDO
            for _, part in pairs(char:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.CanCollide = false
                end
            end
            
            -- Especificamente o HumanoidRootPart
            local rootPart = char:FindFirstChild("HumanoidRootPart")
            if rootPart then
                rootPart.CanCollide = false
                -- Move o personagem ligeiramente para frente para desprender
                rootPart.CFrame = rootPart.CFrame + rootPart.CFrame.LookVector * 0.1
            end
            
            -- Aumenta velocidade para atravessar melhor
            local humanoid = char:FindFirstChild("Humanoid")
            if humanoid then
                if humanoid.WalkSpeed < 30 then
                    humanoid.WalkSpeed = 30
                end
            end
        end
        
        -- Aplica imediatamente
        aplicarNoClip()
        
        -- Conexão Heartbeat (mais estável)
        noClipConnection = runService.Heartbeat:Connect(function()
            if noClipAtivo then
                aplicarNoClip()
            end
        end)
        
        -- Conexão Stepped (para movimento suave)
        noClipStepped = runService.Stepped:Connect(function()
            if noClipAtivo then
                local char = jogador.Character
                if char then
                    local rootPart = char:FindFirstChild("HumanoidRootPart")
                    if rootPart then
                        -- Força a posição para evitar travamentos
                        rootPart.CanCollide = false
                    end
                end
            end
        end)
        
        -- Quando o personagem spawnar
        jogador.CharacterAdded:Connect(function(char)
            wait(0.3)
            if noClipAtivo then
                aplicarNoClip()
            end
        end)
        
        print("✅ NOCLIP ULTRA ESTÁVEL ATIVADO! Atravesse paredes!")
        
    else
        print("🧱 DESATIVANDO NOCLIP...")
        
        -- Restaura colisão
        local char = jogador.Character
        if char then
            for _, part in pairs(char:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.CanCollide = true
                end
            end
            -- Restaura velocidade
            local humanoid = char:FindFirstChild("Humanoid")
            if humanoid then
                humanoid.WalkSpeed = 16
            end
        end
        
        print("❌ NOCLIP DESATIVADO")
    end
end

-- ============================================================
-- ========== ESP COMPLETO (SEM LINE) ==========
-- ============================================================

local function encontrarPersonagem(jogadorAlvo)
    local character = jogadorAlvo.Character
    if character and character:FindFirstChild("Humanoid") then return character end
    
    for _, obj in pairs(workspace:GetChildren()) do
        if obj:IsA("Model") and obj:FindFirstChild("Humanoid") and obj.Name == jogadorAlvo.Name then
            return obj
        end
    end
    return nil
end

local function encontrarPartesPersonagem(character)
    local partes = {}
    if not character then return partes end
    
    local partesPossiveis = {
        "Head", "HumanoidRootPart", "Torso", "UpperTorso", "LowerTorso",
        "LeftArm", "RightArm", "LeftLeg", "RightLeg",
        "LeftUpperArm", "RightUpperArm", "LeftLowerArm", "RightLowerArm",
        "LeftUpperLeg", "RightUpperLeg", "LeftLowerLeg", "RightLowerLeg"
    }
    
    for _, nome in pairs(partesPossiveis) do
        local parte = character:FindFirstChild(nome)
        if parte and parte:IsA("BasePart") then
            table.insert(partes, parte)
        end
    end
    
    if #partes == 0 then
        for _, child in pairs(character:GetChildren()) do
            if child:IsA("BasePart") then
                table.insert(partes, child)
            end
        end
    end
    
    return partes
end

local function atualizarESP()
    for _, drawing in pairs(espDrawings) do
        pcall(function() if drawing then drawing:Remove() end end)
    end
    espDrawings = {}
    
    if not espAtivo then return end
    
    local posicaoPlayer = jogador.Character and jogador.Character:FindFirstChild("HumanoidRootPart")
    if not posicaoPlayer then return end
    
    local viewportSize = camera.ViewportSize
    local centerX = viewportSize.X / 2
    local centerY = viewportSize.Y / 2
    
    for _, jogadorAlvo in pairs(game.Players:GetPlayers()) do
        if jogadorAlvo == jogador then continue end
        
        local character = encontrarPersonagem(jogadorAlvo)
        if not character then continue end
        
        local partes = encontrarPartesPersonagem(character)
        if #partes == 0 then continue end
        
        local posicaoMedia = Vector3.new(0, 0, 0)
        for _, parte in pairs(partes) do
            posicaoMedia = posicaoMedia + parte.Position
        end
        posicaoMedia = posicaoMedia / #partes
        
        local distancia = (posicaoMedia - posicaoPlayer.Position).Magnitude
        if distancia > espDistance then continue end
        
        local screenPos, onScreen = camera:WorldToViewportPoint(posicaoMedia)
        if not onScreen then continue end
        
        local altura = 5
        local head = character:FindFirstChild("Head")
        local root = character:FindFirstChild("HumanoidRootPart") or character:FindFirstChild("Torso")
        if head and root then
            altura = math.abs(head.Position.Y - root.Position.Y) * 1.8
        end
        altura = math.max(altura, 3)
        
        local tamanho = math.max(40, (altura / (distancia + 1)) * 600)
        local largura = tamanho * 0.5
        local cor = painelCor
        
        if espBox then
            local box = Drawing.new("Square")
            box.Size = Vector2.new(largura, tamanho)
            box.Position = Vector2.new(screenPos.X - largura/2, screenPos.Y - tamanho/2)
            box.Color = cor
            box.Thickness = 2
            box.Filled = false
            box.Visible = true
            box.ZIndex = 8
            espDrawings[#espDrawings + 1] = box
        end
        
        if espVida then
            local humanoid = character:FindFirstChild("Humanoid")
            if humanoid then
                local vida = math.clamp(humanoid.Health / humanoid.MaxHealth, 0, 1)
                local vidaLargura = math.min(largura * 0.8, 100)
                local vidaX = screenPos.X - vidaLargura/2
                local vidaY = screenPos.Y + tamanho/2 + 15
                
                local bg = Drawing.new("Square")
                bg.Size = Vector2.new(vidaLargura, 5)
                bg.Position = Vector2.new(vidaX, vidaY)
                bg.Color = Color3.fromRGB(30, 30, 30)
                bg.Filled = true
                bg.Visible = true
                bg.ZIndex = 8
                espDrawings[#espDrawings + 1] = bg
                
                local fill = Drawing.new("Square")
                fill.Size = Vector2.new(vidaLargura * vida, 5)
                fill.Position = Vector2.new(vidaX, vidaY)
                if vida > 0.5 then
                    fill.Color = Color3.fromRGB(0, 255, 0)
                elseif vida > 0.25 then
                    fill.Color = Color3.fromRGB(255, 255, 0)
                else
                    fill.Color = Color3.fromRGB(255, 0, 0)
                end
                fill.Filled = true
                fill.Visible = true
                fill.ZIndex = 9
                espDrawings[#espDrawings + 1] = fill
            end
        end
        
        if espEsqueleto then
            local corEsqueleto = Color3.fromRGB(255, 255, 255)
            
            if head then
                local headPos, headOn = camera:WorldToViewportPoint(head.Position)
                if headOn then
                    local headSize = math.max(12, tamanho * 0.2)
                    local circle = Drawing.new("Circle")
                    circle.Position = Vector2.new(headPos.X, headPos.Y)
                    circle.Radius = headSize
                    circle.Color = corEsqueleto
                    circle.Thickness = 2
                    circle.Filled = false
                    circle.Visible = true
                    circle.ZIndex = 8
                    espDrawings[#espDrawings + 1] = circle
                end
            end
            
            local ombroEsq = character:FindFirstChild("LeftUpperArm") or character:FindFirstChild("LeftArm")
            local ombroDir = character:FindFirstChild("RightUpperArm") or character:FindFirstChild("RightArm")
            local quadril = character:FindFirstChild("HumanoidRootPart") or character:FindFirstChild("Torso")
            local bracoEsq = character:FindFirstChild("LeftLowerArm") or character:FindFirstChild("LeftArm")
            local bracoDir = character:FindFirstChild("RightLowerArm") or character:FindFirstChild("RightArm")
            local pernaEsq = character:FindFirstChild("LeftLowerLeg") or character:FindFirstChild("LeftLeg")
            local pernaDir = character:FindFirstChild("RightLowerLeg") or character:FindFirstChild("RightLeg")
            
            if ombroEsq and ombroDir and quadril then
                local posOmbroEsq, on1 = camera:WorldToViewportPoint(ombroEsq.Position)
                local posOmbroDir, on2 = camera:WorldToViewportPoint(ombroDir.Position)
                local posQuadril, on3 = camera:WorldToViewportPoint(quadril.Position)
                
                if on1 and on2 and on3 then
                    local line1 = Drawing.new("Line")
                    line1.From = Vector2.new(posOmbroEsq.X, posOmbroEsq.Y)
                    line1.To = Vector2.new(posOmbroDir.X, posOmbroDir.Y)
                    line1.Color = corEsqueleto
                    line1.Thickness = 2
                    line1.Transparency = 1
                    line1.Visible = true
                    line1.ZIndex = 10
                    espDrawings[#espDrawings + 1] = line1
                    
                    local line2 = Drawing.new("Line")
                    line2.From = Vector2.new(posOmbroEsq.X, posOmbroEsq.Y)
                    line2.To = Vector2.new(posQuadril.X, posQuadril.Y)
                    line2.Color = corEsqueleto
                    line2.Thickness = 2
                    line2.Transparency = 1
                    line2.Visible = true
                    line2.ZIndex = 10
                    espDrawings[#espDrawings + 1] = line2
                    
                    local line3 = Drawing.new("Line")
                    line3.From = Vector2.new(posOmbroDir.X, posOmbroDir.Y)
                    line3.To = Vector2.new(posQuadril.X, posQuadril.Y)
                    line3.Color = corEsqueleto
                    line3.Thickness = 2
                    line3.Transparency = 1
                    line3.Visible = true
                    line3.ZIndex = 10
                    espDrawings[#espDrawings + 1] = line3
                end
            end
            
            local function desenharLinhaParte(parte1, parte2)
                if parte1 and parte2 then
                    local pos1, on1 = camera:WorldToViewportPoint(parte1.Position)
                    local pos2, on2 = camera:WorldToViewportPoint(parte2.Position)
                    if on1 and on2 then
                        local line = Drawing.new("Line")
                        line.From = Vector2.new(pos1.X, pos1.Y)
                        line.To = Vector2.new(pos2.X, pos2.Y)
                        line.Color = corEsqueleto
                        line.Thickness = 2
                        line.Transparency = 1
                        line.Visible = true
                        line.ZIndex = 10
                        espDrawings[#espDrawings + 1] = line
                    end
                end
            end
            
            desenharLinhaParte(ombroEsq, bracoEsq)
            desenharLinhaParte(ombroDir, bracoDir)
            desenharLinhaParte(quadril, pernaEsq)
            desenharLinhaParte(quadril, pernaDir)
        end
        
        local nome = streamerMode and "Player" or jogadorAlvo.Name
        local text = Drawing.new("Text")
        text.Text = nome
        text.Size = 14
        text.Position = Vector2.new(screenPos.X - 50, screenPos.Y - tamanho/2 - 20)
        text.Color = Color3.fromRGB(255, 255, 255)
        text.Center = true
        text.Visible = true
        text.ZIndex = 9
        espDrawings[#espDrawings + 1] = text
        
        local distText = Drawing.new("Text")
        distText.Text = math.floor(distancia) .. "m"
        distText.Size = 12
        distText.Position = Vector2.new(screenPos.X - 30, screenPos.Y + tamanho/2 + 30)
        distText.Color = Color3.fromRGB(255, 255, 0)
        distText.Center = true
        distText.Visible = true
        distText.ZIndex = 9
        espDrawings[#espDrawings + 1] = distText
    end
end

local function ativarESP(estado)
    espAtivo = estado
    estadoToggles.esp = estado
    
    for _, drawing in pairs(espDrawings) do
        pcall(function() if drawing then drawing:Remove() end end)
    end
    espDrawings = {}
    
    if espRenderConnection then
        espRenderConnection:Disconnect()
        espRenderConnection = nil
    end
    
    if estado then
        print("✅ ESP ATIVADO!")
        espRenderConnection = runService.RenderStepped:Connect(function()
            atualizarESP()
        end)
    else
        print("❌ ESP DESATIVADO")
        for _, drawing in pairs(espDrawings) do
            pcall(function() if drawing then drawing:Remove() end end)
        end
        espDrawings = {}
    end
end

-- ============================================================
-- ========== OUTRAS FUNÇÕES ==========
-- ============================================================

local function ativarFly(estado)
    flyAtivo = estado
    estadoToggles.fly = estado
    if estado then
        flying = true
        local character = jogador.Character
        if not character then return end
        local humanoid = character:FindFirstChild("Humanoid")
        local rootPart = character:FindFirstChild("HumanoidRootPart")
        if not humanoid or not rootPart then return end
        if flyBodyVelocity then flyBodyVelocity:Destroy() end
        if flyBodyGyro then flyBodyGyro:Destroy() end
        flyBodyVelocity = Instance.new("BodyVelocity")
        flyBodyVelocity.Velocity = Vector3.new(0, 0, 0)
        flyBodyVelocity.MaxForce = Vector3.new(4000, 4000, 4000)
        flyBodyVelocity.Parent = rootPart
        flyBodyGyro = Instance.new("BodyGyro")
        flyBodyGyro.CFrame = rootPart.CFrame
        flyBodyGyro.MaxTorque = Vector3.new(4000, 4000, 4000)
        flyBodyGyro.Parent = rootPart
        humanoid.PlatformStand = true
        spawn(function()
            while flying and flyAtivo do
                wait()
                if not jogador.Character then break end
                local root = jogador.Character:FindFirstChild("HumanoidRootPart")
                if not root then break end
                local moveDirection = Vector3.new(0, 0, 0)
                local cameraCFrame = camera.CFrame
                if userInputService:IsKeyDown(Enum.KeyCode.W) then moveDirection = moveDirection + cameraCFrame.LookVector end
                if userInputService:IsKeyDown(Enum.KeyCode.S) then moveDirection = moveDirection - cameraCFrame.LookVector end
                if userInputService:IsKeyDown(Enum.KeyCode.A) then moveDirection = moveDirection - cameraCFrame.RightVector end
                if userInputService:IsKeyDown(Enum.KeyCode.D) then moveDirection = moveDirection + cameraCFrame.RightVector end
                if userInputService:IsKeyDown(Enum.KeyCode.Space) then moveDirection = moveDirection + Vector3.new(0, 1, 0) end
                if userInputService:IsKeyDown(Enum.KeyCode.LeftShift) then moveDirection = moveDirection - Vector3.new(0, 1, 0) end
                if moveDirection.Magnitude > 0 then moveDirection = moveDirection.Unit * flySpeed end
                if flyBodyVelocity then flyBodyVelocity.Velocity = moveDirection end
                if flyBodyGyro then flyBodyGyro.CFrame = cameraCFrame end
            end
        end)
    else
        flying = false
        if flyBodyVelocity then flyBodyVelocity:Destroy(); flyBodyVelocity = nil end
        if flyBodyGyro then flyBodyGyro:Destroy(); flyBodyGyro = nil end
        if jogador.Character then
            local humanoid = jogador.Character:FindFirstChild("Humanoid")
            if humanoid then humanoid.PlatformStand = false end
        end
    end
end

local function ativarInfiniteJump(estado)
    infiniteJumpAtivo = estado
    estadoToggles.infiniteJump = estado
    if estado then
        local jumpConnection = userInputService.JumpRequest:Connect(function()
            if infiniteJumpAtivo and jogador.Character then
                local humanoid = jogador.Character:FindFirstChild("Humanoid")
                if humanoid then humanoid.Jump = true end
            end
        end)
        spawn(function()
            while infiniteJumpAtivo do
                wait(0.05)
                if jogador.Character then
                    local humanoid = jogador.Character:FindFirstChild("Humanoid")
                    if humanoid and not humanoid.Jump and humanoid.FloorMaterial ~= Enum.Material.Air then
                        humanoid.Jump = true
                    end
                end
            end
        end)
        _G.InfiniteJumpConnection = jumpConnection
    else
        if _G.InfiniteJumpConnection then
            _G.InfiniteJumpConnection:Disconnect()
            _G.InfiniteJumpConnection = nil
        end
    end
end

local function ativarNoRecoil(estado)
    noRecoilAtivo = estado
    estadoToggles.noRecoil = estado
    if estado then
        runService.Heartbeat:Connect(function()
            if noRecoilAtivo and jogador.Character then
                for _, tool in pairs(jogador.Character:GetChildren()) do
                    if tool:IsA("Tool") then
                        for _, part in pairs(tool:GetDescendants()) do
                            if part:IsA("Part") or part:IsA("BasePart") then
                                part.Recoil = Vector3.new(0, 0, 0)
                            end
                        end
                    end
                end
            end
        end)
    end
end

local function forcarVelocidadeNoJogo()
    if loopVelocidade then loopVelocidade:Disconnect(); loopVelocidade = nil end
    loopVelocidade = runService.Heartbeat:Connect(function()
        if not forcarVelocidade then return end
        if jogador.Character then
            local humanoid = jogador.Character:FindFirstChild("Humanoid")
            if humanoid and humanoid.WalkSpeed ~= velocidadeAtual then
                humanoid.WalkSpeed = velocidadeAtual
            end
        end
    end)
end

local function mudarVelocidade(valor)
    velocidadeValor = valor
    velocidadeAtual = valor
    forcarVelocidade = true
    if jogador.Character and jogador.Character:FindFirstChild("Humanoid") then
        jogador.Character.Humanoid.WalkSpeed = valor
    end
    forcarVelocidadeNoJogo()
end

local function ativarFOV(estado)
    fovAtivo = estado
    estadoToggles.fov = estado
    if estado then criarFOV() else
        if fovCircle then fovCircle:Remove(); fovCircle = nil end
        if fovRenderConnection then fovRenderConnection:Disconnect(); fovRenderConnection = nil end
    end
end

local function mudarFOVRadius(valor) fovRadius = valor end
local function ativarFOVVisible(estado)
    fovVisible = estado
    estadoToggles.fovVisible = estado
    if fovAtivo then criarFOV() else
        if fovCircle then fovCircle:Remove(); fovCircle = nil end
        if fovRenderConnection then fovRenderConnection:Disconnect(); fovRenderConnection = nil end
    end
end

local function ativarStreamerMode(estado)
    streamerMode = estado
    estadoToggles.streamerMode = estado
end

local function mudarCorPainel(cor)
    painelCor = cor
    cabecalho.BackgroundColor3 = cor
end

local function togglePainel()
    painelVisivel = not painelVisivel
    janela.Visible = painelVisivel
end

local function fecharPainelCompleto()
    if mouseLiberado then ativarLiberaMouse(false) end
    forcarVelocidade = false
    if jogador.Character and jogador.Character:FindFirstChild("Humanoid") then
        jogador.Character.Humanoid.WalkSpeed = 16
    end
    if loopVelocidade then loopVelocidade:Disconnect(); loopVelocidade = nil end
    if silentConnection then silentConnection:Disconnect(); silentConnection = nil end
    if aimbotConnection then aimbotConnection:Disconnect(); aimbotConnection = nil end
    _G.SilentAimTarget = nil
    _G.SilentAimPart = nil
    
    for _, drawing in pairs(espDrawings) do
        pcall(function() if drawing then drawing:Remove() end end)
    end
    espDrawings = {}
    if espRenderConnection then espRenderConnection:Disconnect(); espRenderConnection = nil end
    
    if fovCircle then fovCircle:Remove(); fovCircle = nil end
    if fovRenderConnection then fovRenderConnection:Disconnect(); fovRenderConnection = nil end
    
    if flyAtivo then
        flying = false
        if flyBodyVelocity then flyBodyVelocity:Destroy(); flyBodyVelocity = nil end
        if flyBodyGyro then flyBodyGyro:Destroy(); flyBodyGyro = nil end
        if jogador.Character then
            local humanoid = jogador.Character:FindFirstChild("Humanoid")
            if humanoid then humanoid.PlatformStand = false end
        end
    end
    
    if noClipAtivo then
        ativarNoClip(false)
    end
    
    if _G.InfiniteJumpConnection then
        _G.InfiniteJumpConnection:Disconnect()
        _G.InfiniteJumpConnection = nil
    end
    
    if godModeAtivo then
        ativarGodMode(false)
    end
    if invisivelAtivo then
        ativarInvisivel(false)
    end
    
    gui:Destroy()
end

-- ============================================================
-- ========== MENU ==========
-- ============================================================

local btnAimbot = criarItemMenu("Aimbot", true)
local btnESP = criarItemMenu("ESP", false)
local btnExtras = criarItemMenu("Extras", false)
local btnConfig = criarItemMenu("Config", false)

local function mostrarAimbot()
    limparConteudo()
    btnAimbot.BackgroundColor3 = Color3.fromRGB(90, 70, 220)
    btnESP.BackgroundColor3 = Color3.fromRGB(30, 25, 40)
    btnExtras.BackgroundColor3 = Color3.fromRGB(30, 25, 40)
    btnConfig.BackgroundColor3 = Color3.fromRGB(30, 25, 40)

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1,0,0,25)
    lbl.Position = UDim2.new(0,15,0,10)
    lbl.Text = "⚡ Funções do Aimbot"
    lbl.TextColor3 = painelCor
    lbl.BackgroundTransparency = 1
    lbl.Font = Enum.Font.GothamBold
    lbl.TextSize = 15
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = areaConteudo

    local posY = 45
    criarToggleSalvo("Ativar Aimbot", posY, "aimbot", ativarAimbot)
    posY = posY + 35
    criarToggleSalvo("Silent Aim", posY, "silent", ativarSilent)
    posY = posY + 35
    criarToggleSalvo("Team Check", posY, "teamCheck", ativarTeamCheck)
    posY = posY + 35
    criarDropdown("Mira na Parte", posY, {"Head", "Torso", "Random"}, "Head", mudarHitPart)
    posY = posY + 35
    criarSlider("Suavidade", posY, 1, 100, 30, mudarSmoothness)
    posY = posY + 45
    criarSlider("Distância Máxima", posY, 100, 2000, 1000, mudarDistancia)
end

local function mostrarESP()
    limparConteudo()
    btnAimbot.BackgroundColor3 = Color3.fromRGB(30, 25, 40)
    btnESP.BackgroundColor3 = Color3.fromRGB(90, 70, 220)
    btnExtras.BackgroundColor3 = Color3.fromRGB(30, 25, 40)
    btnConfig.BackgroundColor3 = Color3.fromRGB(30, 25, 40)

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1,0,0,25)
    lbl.Position = UDim2.new(0,15,0,10)
    lbl.Text = "📦 Configurações do ESP"
    lbl.TextColor3 = painelCor
    lbl.BackgroundTransparency = 1
    lbl.Font = Enum.Font.GothamBold
    lbl.TextSize = 15
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = areaConteudo

    local posY = 45
    criarToggleSalvo("Ativar ESP", posY, "esp", ativarESP)
    posY = posY + 35
    criarToggleSalvo("Team Check", posY, "teamCheck", ativarTeamCheck)
    posY = posY + 35
    criarSlider("Distância ESP", posY, 50, 2000, 1000, mudarEspDistance)
    posY = posY + 45
    
    local sep = Instance.new("TextLabel")
    sep.Size = UDim2.new(0.95,0,0,20)
    sep.Position = UDim2.new(0.025,0,0,posY)
    sep.Text = "─ Modos do ESP ─"
    sep.TextColor3 = Color3.fromRGB(150,150,150)
    sep.BackgroundTransparency = 1
    sep.Font = Enum.Font.Gotham
    sep.TextSize = 12
    sep.TextXAlignment = Enum.TextXAlignment.Center
    sep.Parent = areaConteudo
    posY = posY + 25
    
    criarToggleSalvo("💚 ESP Vida", posY, "espVida", ativarEspVida)
    posY = posY + 35
    criarToggleSalvo("🦴 ESP Esqueleto", posY, "espEsqueleto", ativarEspEsqueleto)
    posY = posY + 35
    criarToggleSalvo("📦 ESP Box", posY, "espBox", ativarEspBox)
end

local function mostrarExtras()
    limparConteudo()
    btnAimbot.BackgroundColor3 = Color3.fromRGB(30, 25, 40)
    btnESP.BackgroundColor3 = Color3.fromRGB(30, 25, 40)
    btnExtras.BackgroundColor3 = Color3.fromRGB(90, 70, 220)
    btnConfig.BackgroundColor3 = Color3.fromRGB(30, 25, 40)

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1,0,0,25)
    lbl.Position = UDim2.new(0,15,0,10)
    lbl.Text = "⚙️ Funções Extras"
    lbl.TextColor3 = painelCor
    lbl.BackgroundTransparency = 1
    lbl.Font = Enum.Font.GothamBold
    lbl.TextSize = 15
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = areaConteudo

    local posY = 45
    criarToggleSalvo("🛡️ GOD MODE", posY, "godMode", ativarGodMode)
    posY = posY + 35
    criarToggleSalvo("👻 INVISIBILIDADE", posY, "invisivel", ativarInvisivel)
    posY = posY + 35
    criarToggleSalvo("🧱 ATRAVESSAR PAREDE", posY, "noClip", ativarNoClip)
    posY = posY + 35
    criarToggleSalvo("Fly (WASD + Espaço)", posY, "fly", ativarFly)
    posY = posY + 35
    criarToggleSalvo("Infinite Jump", posY, "infiniteJump", ativarInfiniteJump)
    posY = posY + 35
    criarToggleSalvo("Sem Recuo", posY, "noRecoil", ativarNoRecoil)
    posY = posY + 35
    criarSlider("Velocidade", posY, 1, 250, 16, mudarVelocidade)
    posY = posY + 45
    criarToggleSalvo("FOV", posY, "fov", ativarFOV)
    posY = posY + 35
    criarSlider("FOV Radius", posY, 30, 500, 180, mudarFOVRadius)
    posY = posY + 45
    criarToggleSalvo("FOV Visível", posY, "fovVisible", ativarFOVVisible)
end

local function mostrarConfig()
    limparConteudo()
    btnAimbot.BackgroundColor3 = Color3.fromRGB(30, 25, 40)
    btnESP.BackgroundColor3 = Color3.fromRGB(30, 25, 40)
    btnExtras.BackgroundColor3 = Color3.fromRGB(30, 25, 40)
    btnConfig.BackgroundColor3 = Color3.fromRGB(90, 70, 220)

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1,0,0,25)
    lbl.Position = UDim2.new(0,15,0,10)
    lbl.Text = "⚙️ Configurações"
    lbl.TextColor3 = painelCor
    lbl.BackgroundTransparency = 1
    lbl.Font = Enum.Font.GothamBold
    lbl.TextSize = 15
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = areaConteudo

    local posY = 45
    criarToggleSalvo("Streamer Mode", posY, "streamerMode", ativarStreamerMode)
    posY = posY + 35
    
    local corFOVContainer = Instance.new("Frame")
    corFOVContainer.Size = UDim2.new(0.95, 0, 0, 35)
    corFOVContainer.Position = UDim2.new(0.025, 0, 0, posY)
    corFOVContainer.BackgroundTransparency = 1
    corFOVContainer.Parent = areaConteudo
    
    local corFOVLabel = Instance.new("TextLabel")
    corFOVLabel.Size = UDim2.new(0.3, 0, 1, 0)
    corFOVLabel.Text = "Cor do FOV"
    corFOVLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
    corFOVLabel.BackgroundTransparency = 1
    corFOVLabel.Font = Enum.Font.Gotham
    corFOVLabel.TextSize = 13
    corFOVLabel.TextXAlignment = Enum.TextXAlignment.Left
    corFOVLabel.Parent = corFOVContainer
    
    local coresFOV = {
        Color3.fromRGB(255, 255, 255),
        Color3.fromRGB(255, 0, 0),
        Color3.fromRGB(0, 255, 0),
        Color3.fromRGB(0, 150, 255),
        Color3.fromRGB(255, 255, 0),
        Color3.fromRGB(255, 150, 0),
        Color3.fromRGB(205, 35, 185),
        Color3.fromRGB(150, 0, 255)
    }
    
    for i, cor in pairs(coresFOV) do
        local btn = Instance.new("TextButton")
        btn.Size = UDim2.new(0.07, 0, 0.6, 0)
        btn.Position = UDim2.new(0.35 + (i-1) * 0.075, 0, 0.2, 0)
        btn.BackgroundColor3 = cor
        btn.BorderSizePixel = 1
        btn.BorderColor3 = Color3.fromRGB(80, 80, 80)
        btn.Text = ""
        btn.Parent = corFOVContainer
        btn.AutoButtonColor = false
        btn.MouseButton1Click:Connect(function() mudarCorFOV(cor) end)
    end
    
    posY = posY + 45
    
    local corContainer = Instance.new("Frame")
    corContainer.Size = UDim2.new(0.95, 0, 0, 35)
    corContainer.Position = UDim2.new(0.025, 0, 0, posY)
    corContainer.BackgroundTransparency = 1
    corContainer.Parent = areaConteudo
    
    local corLabel = Instance.new("TextLabel")
    corLabel.Size = UDim2.new(0.3, 0, 1, 0)
    corLabel.Text = "Cor do Painel"
    corLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
    corLabel.BackgroundTransparency = 1
    corLabel.Font = Enum.Font.Gotham
    corLabel.TextSize = 13
    corLabel.TextXAlignment = Enum.TextXAlignment.Left
    corLabel.Parent = corContainer
    
    local cores = {
        Color3.fromRGB(205, 35, 185),
        Color3.fromRGB(255, 0, 0),
        Color3.fromRGB(0, 150, 255),
        Color3.fromRGB(0, 255, 0),
        Color3.fromRGB(255, 150, 0),
        Color3.fromRGB(150, 0, 255)
    }
    
    for i, cor in pairs(cores) do
        local btn = Instance.new("TextButton")
        btn.Size = UDim2.new(0.08, 0, 0.6, 0)
        btn.Position = UDim2.new(0.35 + (i-1) * 0.1, 0, 0.2, 0)
        btn.BackgroundColor3 = cor
        btn.BorderSizePixel = 1
        btn.BorderColor3 = Color3.fromRGB(80, 80, 80)
        btn.Text = ""
        btn.Parent = corContainer
        btn.AutoButtonColor = false
        btn.MouseButton1Click:Connect(function() mudarCorPainel(cor) end)
    end
    
    posY = posY + 45
    
    local btnFecharCompleto = Instance.new("TextButton")
    btnFecharCompleto.Size = UDim2.new(0.6, 0, 0, 35)
    btnFecharCompleto.Position = UDim2.new(0.2, 0, 0, posY)
    btnFecharCompleto.Text = "🔴 FECHAR PAINEL COMPLETO"
    btnFecharCompleto.TextColor3 = Color3.fromRGB(255, 100, 100)
    btnFecharCompleto.BackgroundColor3 = Color3.fromRGB(40, 20, 20)
    btnFecharCompleto.BorderSizePixel = 1
    btnFecharCompleto.BorderColor3 = Color3.fromRGB(80, 40, 40)
    btnFecharCompleto.Font = Enum.Font.GothamBold
    btnFecharCompleto.TextSize = 14
    btnFecharCompleto.Parent = areaConteudo
    btnFecharCompleto.AutoButtonColor = false
    btnFecharCompleto.MouseButton1Click:Connect(fecharPainelCompleto)
end

-- ============================================================
-- ========== AÇÕES ==========
-- ============================================================

btnAimbot.MouseButton1Click:Connect(mostrarAimbot)
btnESP.MouseButton1Click:Connect(mostrarESP)
btnExtras.MouseButton1Click:Connect(mostrarExtras)
btnConfig.MouseButton1Click:Connect(mostrarConfig)

userInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode.Insert then togglePainel() end
end)

botaoFecharCabecalho.MouseButton1Click:Connect(togglePainel)

-- ============================================================
-- ========== INICIALIZA ==========
-- ============================================================

mostrarAimbot()

print("✅ LZ XITER CARREGADO!")
print("🖱️ Pressione ALT para LIBERAR ou TRAVAR o mouse!")
print("⌨️ Pressione INSERT para ABRIR/FECHAR o painel!")
print("🛡️ GOD MODE ULTRA RÁPIDO na aba Extras!")
print("👻 INVISIBILIDADE na aba Extras!")
print("🧱 ATRAVESSAR PAREDE ULTRA ESTÁVEL na aba Extras!")
print("📦 ESP: Vida | Esqueleto | Box")
print("✈️ FLY: WASD + Espaço")
