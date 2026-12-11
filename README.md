-- ============================================================
-- 💜 VexVoid Hub v1.9 — TPWALK + SPIN + AUTO-GRAB integrado
-- Author: Ezequiel | Folder: LeaderEze
-- SIN notificaciones al activar/desactivar | clics fijos 5/frame
-- ============================================================

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local LocalPlayer = Players.LocalPlayer

-- ─── LIMPIEZA DE EJECUCIONES ANTERIORES ───
pcall(function()
    if getgenv().__VexVoidConns then
        for _, c in ipairs(getgenv().__VexVoidConns) do
            pcall(function() c:Disconnect() end)
        end
    end
end)
getgenv().__VexVoidConns = {}

local function Registrar(c)
    if c then table.insert(getgenv().__VexVoidConns, c) end
    return c
end

pcall(function()
    local contenedores = {}
    if gethui then table.insert(contenedores, gethui()) end
    pcall(function() table.insert(contenedores, game:GetService("CoreGui")) end)
    pcall(function() table.insert(contenedores, LocalPlayer:WaitForChild("PlayerGui")) end)
    for _, cont in ipairs(contenedores) do
        for _, h in ipairs(cont:GetChildren()) do
            if h.Name == "VexVoidCirculos" or h.Name == "VexVoidError"
                or h.Name == "VexVoidGui" then
                h:Destroy()
            end
        end
    end
end)

-- ─── REPARAR WAITS CORRUPTOS DE VERSIONES ANTERIORES ───
local genv = (typeof(getgenv) == "function" and getgenv()) or _G
if genv.__SpeedAnim_OrigWait then
    pcall(function() task.wait = genv.__SpeedAnim_OrigWait end)
end
if genv.__SpeedAnim_OrigWait2 then
    pcall(function() wait = genv.__SpeedAnim_OrigWait2 end)
end

-- Paleta violeta
local VIOLETA = Color3.fromRGB(170, 85, 255)
local VIOLETA_CLARO = Color3.fromRGB(220, 180, 255)

-- ============================================================
-- 🛑 CAJA DE ERROR EN PANTALLA
-- ============================================================
local function MostrarError(titulo, msg)
    warn("[VexVoid] " .. tostring(titulo) .. " → " .. tostring(msg))
    pcall(function()
        local sg = Instance.new("ScreenGui")
        sg.Name = "VexVoidError"
        sg.ResetOnSpawn = false
        local okParent = pcall(function()
            if gethui then sg.Parent = gethui() else sg.Parent = game:GetService("CoreGui") end
        end)
        if not okParent then sg.Parent = LocalPlayer:WaitForChild("PlayerGui") end

        local f = Instance.new("Frame", sg)
        f.Size = UDim2.new(0, 420, 0, 220)
        f.Position = UDim2.new(0.5, -210, 0.12, 0)
        f.BackgroundColor3 = Color3.fromRGB(30, 10, 16)
        f.BorderSizePixel = 0
        f.Active = true
        Instance.new("UICorner", f).CornerRadius = UDim.new(0, 10)

        local st = Instance.new("UIStroke", f)
        st.Thickness = 2
        st.Color = Color3.fromRGB(255, 70, 90)

        local t = Instance.new("TextLabel", f)
        t.Size = UDim2.new(1, -20, 0, 28)
        t.Position = UDim2.new(0, 10, 0, 8)
        t.BackgroundTransparency = 1
        t.Font = Enum.Font.GothamBold
        t.Text = "❌ " .. tostring(titulo)
        t.TextColor3 = Color3.fromRGB(255, 110, 120)
        t.TextSize = 15
        t.TextXAlignment = Enum.TextXAlignment.Left

        local d = Instance.new("TextLabel", f)
        d.Size = UDim2.new(1, -20, 1, -48)
        d.Position = UDim2.new(0, 10, 0, 38)
        d.BackgroundColor3 = Color3.fromRGB(20, 6, 10)
        d.BorderSizePixel = 0
        d.Font = Enum.Font.Code
        d.Text = tostring(msg)
        d.TextColor3 = Color3.fromRGB(255, 195, 195)
        d.TextSize = 12
        d.TextWrapped = true
        d.TextXAlignment = Enum.TextXAlignment.Left
        d.TextYAlignment = Enum.TextYAlignment.Top
        Instance.new("UICorner", d).CornerRadius = UDim.new(0, 6)
    end)
end

-- ============================================================
-- 📦 CARGA ROBUSTA DE WINDUI (2 URLs + validación)
-- ============================================================
local URLS_WINDUI = {
    "https://github.com/Footagesus/WindUI/releases/latest/download/main.lua",
    "https://raw.githubusercontent.com/Footagesus/WindUI/main/main.lua",
}

local function IntentarCargarWindUI(url)
    local okHttp, src = pcall(function() return game:HttpGet(url) end)
    if not okHttp then return nil, "HttpGet falló: " .. tostring(src) end
    if type(src) ~= "string" or #src < 200 then
        return nil, "Respuesta vacía o inválida (" .. url .. ")"
    end
    local chunk, errC = loadstring(src)
    if not chunk then return nil, "Error al compilar: " .. tostring(errC) end
    local okRun, res = pcall(chunk)
    if not okRun then return nil, "Error al ejecutar: " .. tostring(res) end
    if type(res) ~= "table" then
        res = getgenv().WindUI or _G.WindUI
    end
    if type(res) ~= "table" then
        return nil, "WindUI no devolvió la librería (¿GitHub bloqueado?)"
    end
    return res
end

local WindUI = nil
local ultimoError = "sin intentos"
for _, url in ipairs(URLS_WINDUI) do
    local res, err = IntentarCargarWindUI(url)
    if res then
        WindUI = res
        break
    end
    ultimoError = tostring(err)
end

if not WindUI then
    MostrarError("No se pudo cargar WindUI", ultimoError)
    return
end

-- ============================================================
-- ESTADO GLOBAL (declarado ANTES de los closures)
-- ============================================================
getgenv().VexVoid = {
    TPWALK_ON    = false,
    TPWALK_SPEED = 0.50,   -- multiplicador 0.50 → 10.00 (x55 studs/s)
    SPIN_ON      = false,
    SPIN_SPEED   = 250,    -- FIJA, no modificable
    SPIN_DIR     = 1,      -- 1 = derecha ↻ | -1 = izquierda ↺
    AUTOGRAB_ON  = false,
    AUTOGRAB_CPF = 5,      -- FIJO en 5, no modificable
}
getgenv().TPWalkEnabled = false
getgenv().TPWalkSpeed = 0.50
getgenv().SpinEnabled = false
getgenv().SpinSpeed = 250
getgenv().SpinDir = 1

-- VELOCIDAD FIJA DEL SPIN (bloqueada)
local VELOCIDAD_FIJA = 250
-- CLICS FIJOS POR FOTOGRAMA (bloqueado)
local CLICS_FIJOS = 5

-- TPWALK
local TPWalkEnabled = false
local TPWalkConn = nil
local erroresConsecutivos = 0
local ultimaEscrituraRot = 0
local sincronizandoTP = false

-- SPIN
local SpinEnabled = false
local SpinConn = nil
local SpinDir = 1
local erroresSpin = 0
local sincronizandoSpin = false

-- AUTO-GRAB (config del usuario)
local SCAN_CACHE_TIME = 0.01
local MAX_ERRORS = 5

local autoGrabOn = false
local statusRef = nil
local btnAutoGrab = nil
local autoGrabConn = nil
local renderGrabConn = nil
local animGlowConn = nil
local erroresGrab = 0
local lastScan = 0
local cachedGrabBtn = nil
local sincronizandoGrab = false

-- UI
local CirculoTP, CirculoSpin = nil, nil
local AnilloTP, AnilloSpin = nil, nil
local ToggleTP, ToggleSpin, ToggleGrab = nil, nil, nil

-- Forward declarations (usadas dentro de closures)
local SincronizarUITP
local SincronizarUISpin
local SincronizarUIGrab
local ActualizarCirculoTP
local ActualizarCirculoSpin
local ActualizarPanelGrab

-- ============================================================
-- ⚙️ LÓGICA TPWALK (velocity x55 + anti-rubberband + shift lock)
-- ============================================================
local function RestaurarMovimiento()
    pcall(function()
        local character = LocalPlayer.Character
        if not character then return end
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        if not humanoid then return end
        humanoid.Sit = false
        humanoid:SetStateEnabled(Enum.HumanoidStateType.Seated, true)
        humanoid:SetStateEnabled(Enum.HumanoidStateType.FallingDown, true)
        humanoid:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, true)
        humanoid:SetStateEnabled(Enum.HumanoidStateType.PlatformStanding, true)
        humanoid.PlatformStand = false
        humanoid.AutoRotate = true
    end)
end

local function SetTPWalk(s)
    if s == TPWalkEnabled then return end
    TPWalkEnabled = s
    getgenv().TPWalkEnabled = s
    getgenv().VexVoid.TPWALK_ON = s

    if s then
        if not TPWalkConn then
            erroresConsecutivos = 0
            TPWalkConn = Registrar(RunService.RenderStepped:Connect(function()
                local ok = pcall(function()
                    if not getgenv().TPWalkEnabled then return end

                    local character = LocalPlayer.Character
                    if not character then return end

                    local humanoid = character:FindFirstChildOfClass("Humanoid")
                    local hrp = character:FindFirstChild("HumanoidRootPart")
                    local camera = workspace.CurrentCamera
                    if not humanoid or not hrp or not camera then return end

                    -- Anti-rubberband
                    humanoid.Sit = true
                    humanoid:SetStateEnabled(Enum.HumanoidStateType.Seated, false)
                    humanoid:SetStateEnabled(Enum.HumanoidStateType.FallingDown, false)
                    humanoid:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, false)
                    humanoid:SetStateEnabled(Enum.HumanoidStateType.PlatformStanding, false)
                    humanoid.PlatformStand = false

                    -- Shift Lock: yaw con la cámara (throttle 0.1s, solo si delta > 0.12)
                    local shiftLockActivo = (UserInputService.MouseBehavior == Enum.MouseBehavior.LockCenter)
                    if shiftLockActivo then
                        humanoid.AutoRotate = false
                        local camLook = camera.CFrame.LookVector
                        local objetivo = math.atan2(-camLook.X, -camLook.Z)
                        local look = hrp.CFrame.LookVector
                        local actual = math.atan2(-look.X, -look.Z)
                        local delta = math.abs(objetivo - actual)
                        if delta > math.pi then delta = 2 * math.pi - delta end
                        if delta > 0.12 and (tick() - ultimaEscrituraRot) >= 0.1 then
                            ultimaEscrituraRot = tick()
                            hrp.CFrame = CFrame.new(hrp.Position) * CFrame.Angles(0, objetivo, 0)
                        end
                    else
                        humanoid.AutoRotate = true
                    end

                    -- Movimiento (AssemblyLinearVelocity cada frame permitido)
                    if humanoid.MoveDirection.Magnitude > 0.1 then
                        local mult = getgenv().VexVoid.TPWALK_SPEED * 55
                        hrp.AssemblyLinearVelocity = Vector3.new(
                            humanoid.MoveDirection.X * mult,
                            hrp.AssemblyLinearVelocity.Y,
                            humanoid.MoveDirection.Z * mult
                        )
                    end
                end)

                if ok then
                    erroresConsecutivos = 0
                else
                    erroresConsecutivos += 1
                    if erroresConsecutivos >= 6 then
                        SetTPWalk(false)
                        pcall(function() SincronizarUITP() end)
                        pcall(function()
                            WindUI:Notify({ Title = "TPWALK", Content = "Auto-apagado por errores consecutivos", Duration = 3 })
                        end)
                    end
                end
            end))
        end
    else
        if TPWalkConn then TPWalkConn:Disconnect(); TPWalkConn = nil end
        RestaurarMovimiento()
    end
end

-- ============================================================
-- 🌀 LÓGICA SPIN (AssemblyAngularVelocity 250 rad/s fija)
-- ============================================================
local function RestaurarGiro()
    pcall(function()
        local character = LocalPlayer.Character
        if not character then return end
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        local hrp = character:FindFirstChild("HumanoidRootPart")
        if humanoid then humanoid.AutoRotate = true end
        if hrp then hrp.AssemblyAngularVelocity = Vector3.zero end
    end)
end

local function SetSpin(s)
    if s == SpinEnabled then return end
    SpinEnabled = s
    getgenv().SpinEnabled = s
    getgenv().VexVoid.SPIN_ON = s

    if s then
        if not SpinConn then
            erroresSpin = 0
            SpinConn = Registrar(RunService.RenderStepped:Connect(function()
                if not getgenv().SpinEnabled then return end
                local ok = pcall(function()
                    local character = LocalPlayer.Character
                    if not character then return end
                    local humanoid = character:FindFirstChildOfClass("Humanoid")
                    local hrp = character:FindFirstChild("HumanoidRootPart")
                    if not humanoid or not hrp then return end
                    -- Anti-reorientación del juego
                    humanoid.AutoRotate = false
                    -- Giro continuo en Y a velocidad FIJA
                    hrp.AssemblyAngularVelocity = Vector3.new(
                        0,
                        VELOCIDAD_FIJA * getgenv().SpinDir,
                        0
                    )
                end)
                if ok then
                    erroresSpin = 0
                else
                    erroresSpin += 1
                    if erroresSpin >= 6 then
                        SetSpin(false)
                        pcall(function() SincronizarUISpin() end)
                        pcall(function()
                            WindUI:Notify({ Title = "SPIN", Content = "Auto-apagado por errores consecutivos", Duration = 3 })
                        end)
                    end
                end
            end))
        end
    else
        if SpinConn then SpinConn:Disconnect(); SpinConn = nil end
        RestaurarGiro()
    end
end

-- ============================================================
-- ✊ LÓGICA AUTO-GRAB (multi-click del usuario, sin hooks)
-- ═══════════════════════════════════════════════════════════
local GRAB_KEYWORDS = {
    "agarra", "agarrar", "agarre", "grab", "grip",
    "hold", "catch", "toma", "tomar"
}

local function isGrabButton(obj)
    if not (obj:IsA("TextButton") or obj:IsA("ImageButton")) then
        return false
    end
    if not obj.Visible or not obj.Active then
        return false
    end
    local txt = ""
    pcall(function()
        if obj:IsA("TextButton") then
            txt = string.lower(obj.Text or "")
        end
    end)
    local name = string.lower(obj.Name or "")
    for _, kw in ipairs(GRAB_KEYWORDS) do
        if string.find(txt, kw, 1, true) or string.find(name, kw, 1, true) then
            return true
        end
    end
    return false
end

local function findGrabButton()
    if cachedGrabBtn and cachedGrabBtn.Parent and cachedGrabBtn.Visible then
        return cachedGrabBtn
    end
    cachedGrabBtn = nil

    local now = tick()
    if now - lastScan < SCAN_CACHE_TIME then
        return nil
    end
    lastScan = now

    local found = nil
    pcall(function()
        local pg = LocalPlayer:FindFirstChild("PlayerGui") or LocalPlayer:WaitForChild("PlayerGui")
        for _, desc in ipairs(pg:GetDescendants()) do
            if isGrabButton(desc) then
                found = desc
                break
            end
        end
    end)

    cachedGrabBtn = found
    return found
end

local function fireGrabButton(btn)
    if not btn or not btn.Parent then return end
    local hasFireSignal = (typeof(firesignal) == "function")
    local isBtnClass = (btn:IsA("TextButton") or btn:IsA("ImageButton"))

    -- CLICS FIJOS EN 5 (bloqueado)
    for _ = 1, CLICS_FIJOS do
        if hasFireSignal then
            pcall(function() firesignal(btn.Activated) end)
            if isBtnClass then
                pcall(function()
                    firesignal(btn.MouseButton1Click)
                    firesignal(btn.MouseButton1Down)
                end)
            end
        else
            pcall(function() btn:Activate() end)
        end
    end
end

local function stopAutoGrab()
    pcall(function()
        if autoGrabConn then autoGrabConn:Disconnect(); autoGrabConn = nil end
        if renderGrabConn then renderGrabConn:Disconnect(); renderGrabConn = nil end
    end)
    cachedGrabBtn = nil
end

local function startAutoGrab()
    pcall(function()
        if autoGrabConn then autoGrabConn:Disconnect() end
        if renderGrabConn then renderGrabConn:Disconnect() end

        local function stepGrab()
            if not autoGrabOn then return end
            local btn = findGrabButton()
            if btn then
                fireGrabButton(btn)
            end
        end

        -- Doble ejecución simultánea (Heartbeat + RenderStepped)
        autoGrabConn = Registrar(RunService.Heartbeat:Connect(stepGrab))
        renderGrabConn = Registrar(RunService.RenderStepped:Connect(stepGrab))
    end)
end

local function SetAutoGrab(s)
    if s == autoGrabOn then return end
    autoGrabOn = s
    getgenv().VexVoid.AUTOGRAB_ON = s

    if s then
        erroresGrab = 0
        local ok = pcall(startAutoGrab)
        if not ok then
            autoGrabOn = false
            getgenv().VexVoid.AUTOGRAB_ON = false
            stopAutoGrab()
        end
    else
        stopAutoGrab()
    end
    pcall(function() ActualizarPanelGrab() end)
end

-- ============================================================
-- 💜 VENTANA PRINCIPAL — SECUENCIA DE FALLBACKS
-- (Theme "Violet" NO existe → "Amethyst")
-- ============================================================
local Window = nil
local erroresVentana = {}

local CONFIGS_VENTANA = {
    -- 1) Config completa (la tuya, con tema corregido)
    function()
        return WindUI:CreateWindow({
            Title = "VexVoid",
            Icon = "sword",
            Author = "Ezequiel",
            Folder = "LeaderEze",
            Size = UDim2.fromOffset(480, 380),
            MinSize = Vector2.new(420, 320),
            MaxSize = Vector2.new(700, 550),
            Transparent = true,
            Theme = "Amethyst",
            Resizable = true,
            SideBarWidth = 150,
            Background = "rbxassetid://139627524435454",
            BackgroundImageTransparency = 0.35,
            HideSearchBar = true,
            OpenButton = {
                Title = "VexVoid",
                Icon = "sword",
                Enabled = true,
                Draggable = true,
                OnlyMobile = false,
                CornerRadius = UDim.new(1, 0),
                StrokeThickness = 2,
                Scale = 1,
            },
        })
    end,
    -- 2) Config media
    function()
        return WindUI:CreateWindow({
            Title = "VexVoid",
            Icon = "sword",
            Author = "Ezequiel",
            Folder = "LeaderEze",
            Size = UDim2.fromOffset(480, 380),
            Transparent = true,
            Theme = "Amethyst",
            OpenButton = {
                Title = "VexVoid",
                Icon = "sword",
                Enabled = true,
                Draggable = true,
                OnlyMobile = false,
            },
        })
    end,
    -- 3) Media sin tema
    function()
        return WindUI:CreateWindow({
            Title = "VexVoid",
            Icon = "sword",
            Author = "Ezequiel",
            Folder = "LeaderEze",
            Size = UDim2.fromOffset(480, 380),
        })
    end,
    -- 4) Mínima absoluta
    function()
        return WindUI:CreateWindow({ Title = "VexVoid" })
    end,
}

for i, crear in ipairs(CONFIGS_VENTANA) do
    local ok, res = pcall(crear)
    if ok and res ~= nil then
        Window = res
        break
    end
    table.insert(erroresVentana, "Config #" .. i .. ": " .. tostring(res))
end

if not Window then
    MostrarError("CreateWindow falló (todos los intentos)", table.concat(erroresVentana, "\n\n"))
    return
end

-- ============================================================
-- PESTAÑA: TPWALK
-- ============================================================
local okTP, errTP = pcall(function()
    local TabTP = Window:Tab({ Title = "TPWALK", Icon = "footprints" })

    TabTP:Section({ Title = "Movimiento IY-style" })

    ToggleTP = TabTP:Toggle({
        Title = "Activar TPWALK",
        Desc = "AssemblyLinearVelocity + anti-rubberband + shift lock",
        Default = false,
        Callback = function(state)
            if sincronizandoTP then return end
            SetTPWalk(state)
            pcall(function() ActualizarCirculoTP() end)
        end
    })

    TabTP:Slider({
        Title = "Velocidad (multiplicador)",
        Value = { Min = 0.5, Max = 10, Default = 0.5 },
        Step = 0.05,
        Callback = function(value)
            getgenv().VexVoid.TPWALK_SPEED = value
            getgenv().TPWalkSpeed = value
        end
    })

    TabTP:Toggle({
        Title = "Botón círculo flotante ⚡",
        Desc = "Toggle instantáneo de TPWALK",
        Default = true,
        Callback = function(state)
            if CirculoTP then CirculoTP.Visible = state end
        end
    })

    TabTP:Button({
        Title = "Info velocidad",
        Desc = "Muestra studs/s equivalentes",
        Callback = function()
            local vel = getgenv().VexVoid.TPWALK_SPEED
            WindUI:Notify({
                Title = "TPWALK",
                Content = "x" .. string.format("%.2f", vel) .. " ≈ " .. math.floor(vel * 55 + 0.5) .. " studs/s",
                Duration = 3
            })
        end
    })
end)
if not okTP then MostrarError("Pestaña TPWALK", errTP) end

-- ============================================================
-- PESTAÑA: SPIN (velocidad FIJA 250 rad/s)
-- ============================================================
local okSpin, errSpin = pcall(function()
    local TabSpin = Window:Tab({ Title = "SPIN", Icon = "rotate-cw" })

    TabSpin:Section({ Title = "Giro de personaje" })

    ToggleSpin = TabSpin:Toggle({
        Title = "Activar SPIN",
        Desc = "AssemblyAngularVelocity en Y + AutoRotate off",
        Default = false,
        Callback = function(state)
            if sincronizandoSpin then return end
            SetSpin(state)
            pcall(function() ActualizarCirculoSpin() end)
        end
    })

    TabSpin:Toggle({
        Title = "Dirección ↻ derecha",
        Desc = "ON = ↻ derecha | OFF = ↺ izquierda",
        Default = true,
        Callback = function(state)
            SpinDir = state and 1 or -1
            getgenv().SpinDir = SpinDir
            getgenv().VexVoid.SPIN_DIR = SpinDir
        end
    })

    TabSpin:Button({
        Title = "Velocidad fija: 250 rad/s 🔒",
        Desc = "Bloqueada a propósito",
        Callback = function()
            WindUI:Notify({
                Title = "SPIN",
                Content = "Velocidad fija 250 rad/s (no modificable)",
                Duration = 2
            })
        end
    })

    TabSpin:Toggle({
        Title = "Botón círculo flotante 🌀",
        Desc = "Toggle instantáneo de SPIN",
        Default = true,
        Callback = function(state)
            if CirculoSpin then CirculoSpin.Visible = state end
        end
    })
end)
if not okSpin then MostrarError("Pestaña SPIN", errSpin) end

-- ============================================================
-- PESTAÑA: AUTO-GRAB (clics FIJOS en 5)
-- ============================================================
local okGrab, errGrab = pcall(function()
    local TabGrab = Window:Tab({ Title = "AUTO-GRAB", Icon = "hand" })

    TabGrab:Section({ Title = "Multi-click sin hooks" })

    ToggleGrab = TabGrab:Toggle({
        Title = "Activar AUTO-GRAB",
        Desc = "5 clics por fotograma (Heartbeat + RenderStepped)",
        Default = false,
        Callback = function(state)
            if sincronizandoGrab then return end
            SetAutoGrab(state)
        end
    })

    TabGrab:Button({
        Title = "Clics fijos: 5/frame 🔒",
        Desc = "Bloqueados a propósito",
        Callback = function()
            WindUI:Notify({
                Title = "AUTO-GRAB",
                Content = "5 clics por fotograma (no modificable)",
                Duration = 2
            })
        end
    })

    TabGrab:Toggle({
        Title = "Panel flotante ✊",
        Desc = "Mostrar/ocultar el panel con botón de agarre",
        Default = true,
        Callback = function(state)
            if _G.__VexVoidPanelGrab then _G.__VexVoidPanelGrab.Visible = state end
        end
    })

    TabGrab:Button({
        Title = "Estado del auto-agarre",
        Desc = "ON/OFF + clics por fotograma",
        Callback = function()
            WindUI:Notify({
                Title = "AUTO-GRAB",
                Content = (autoGrabOn and "ON ✓" or "OFF") .. " | 5 clics/frame",
                Duration = 3
            })
        end
    })
end)
if not okGrab then MostrarError("Pestaña AUTO-GRAB", errGrab) end

-- ============================================================
-- ⭕ BOTONES CÍRCULO FLOTANTES (TPWALK ⚡ + SPIN 🌀)
-- ============================================================
local okCirc, errCirc = pcall(function()
    local gui = Instance.new("ScreenGui")
    gui.Name = "VexVoidCirculos"
    gui.ResetOnSpawn = false
    gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

    local puesto = pcall(function()
        if gethui then gui.Parent = gethui() else gui.Parent = game:GetService("CoreGui") end
    end)
    if not puesto then pcall(function() gui.Parent = LocalPlayer:WaitForChild("PlayerGui") end) end

    -- Drag manual (móvil + PC)
    local function HacerDraggable(obj)
        local arrastrando = false
        local posIni, puntoIni
        obj.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1
                or input.UserInputType == Enum.UserInputType.Touch then
                arrastrando = true
                puntoIni = input.Position
                posIni = obj.Position
            end
        end)
        UserInputService.InputChanged:Connect(function(input)
            if not arrastrando then return end
            if input.UserInputType == Enum.UserInputType.MouseMovement
                or input.UserInputType == Enum.UserInputType.Touch then
                local delta = input.Position - puntoIni
                obj.Position = UDim2.new(
                    posIni.X.Scale, posIni.X.Offset + delta.X,
                    posIni.Y.Scale, posIni.Y.Offset + delta.Y
                )
            end
        end)
        UserInputService.InputEnded:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1
                or input.UserInputType == Enum.UserInputType.Touch then
                arrastrando = false
            end
        end)
    end

    local function CrearCirculo(nombre, texto, posY, textoSize)
        local c = Instance.new("TextButton")
        c.Name = nombre
        c.Size = UDim2.new(0, 52, 0, 52)
        c.Position = UDim2.new(1, -72, posY, 0)
        c.AnchorPoint = Vector2.new(0, 0)
        c.BackgroundColor3 = VIOLETA
        c.Font = Enum.Font.GothamBlack
        c.Text = texto
        c.TextSize = textoSize
        c.TextColor3 = Color3.fromRGB(255, 255, 255)
        c.BorderSizePixel = 0
        c.AutoButtonColor = false
        c.Active = true
        c.Parent = gui
        Instance.new("UICorner", c).CornerRadius = UDim.new(1, 0)

        local anillo = Instance.new("UIStroke")
        anillo.Thickness = 3
        anillo.Color = VIOLETA_CLARO
        anillo.Transparency = 0.3
        anillo.Parent = c

        local halo = Instance.new("UIStroke")
        halo.Thickness = 1.5
        halo.Color = Color3.fromRGB(255, 255, 255)
        halo.Transparency = 0.7
        halo.Parent = c

        -- Pulso continuo
        local tweenInfo = TweenInfo.new(0.9, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true)
        TweenService:Create(anillo, tweenInfo, { Thickness = 8, Transparency = 0.75 }):Play()

        HacerDraggable(c)
        return c, anillo
    end

    CirculoTP, AnilloTP = CrearCirculo("CirculoTP", "⚡", 0.72, 22)
    CirculoSpin, AnilloSpin = CrearCirculo("CirculoSpin", "🌀", 0.62, 20)

    ActualizarCirculoTP = function()
        if not CirculoTP then return end
        if TPWalkEnabled then
            CirculoTP.BackgroundColor3 = VIOLETA
            AnilloTP.Color = VIOLETA_CLARO
        else
            CirculoTP.BackgroundColor3 = Color3.fromRGB(70, 60, 100)
            AnilloTP.Color = VIOLETA
        end
    end

    ActualizarCirculoSpin = function()
        if not CirculoSpin then return end
        if SpinEnabled then
            CirculoSpin.BackgroundColor3 = VIOLETA
            AnilloSpin.Color = VIOLETA_CLARO
        else
            CirculoSpin.BackgroundColor3 = Color3.fromRGB(70, 60, 100)
            AnilloSpin.Color = VIOLETA
        end
    end

    Registrar(CirculoTP.MouseButton1Click:Connect(function()
        SetTPWalk(not TPWalkEnabled)
        SincronizarUITP()
    end))

    Registrar(CirculoSpin.MouseButton1Click:Connect(function()
        SetSpin(not SpinEnabled)
        SincronizarUISpin()
    end))

    ActualizarCirculoTP()
    ActualizarCirculoSpin()
end)
if not okCirc then MostrarError("Círculos flotantes", errCirc) end

-- ============================================================
-- ✊ PANEL FLOTANTE AUTO-GRAB (con animación de colores)
-- ============================================================
local okPanel, errPanel = pcall(function()
    local playerGui = LocalPlayer:WaitForChild("PlayerGui")

    local gui = Instance.new("ScreenGui")
    gui.Name = "VexVoidGui"
    gui.ResetOnSpawn = false

    local puesto = pcall(function()
        if gethui then gui.Parent = gethui() else gui.Parent = game:GetService("CoreGui") end
    end)
    if not puesto then pcall(function() gui.Parent = playerGui end) end

    local frame = Instance.new("Frame", gui)
    frame.Size = UDim2.new(0.15, 0, 0.15, 0)
    frame.Position = UDim2.new(0.83, 0, 0.38, 0)
    frame.BackgroundColor3 = Color3.fromRGB(16, 12, 24)
    frame.Active = true
    pcall(function() frame.Draggable = true end)

    local frameCorner = Instance.new("UICorner", frame)
    frameCorner.CornerRadius = UDim.new(0, 8)

    local frameStroke = Instance.new("UIStroke", frame)
    frameStroke.Thickness = 2.5
    frameStroke.Color = Color3.fromRGB(170, 50, 255)

    statusRef = Instance.new("TextLabel", frame)
    statusRef.Size = UDim2.new(0.9, 0, 0.32, 0)
    statusRef.Position = UDim2.new(0.05, 0, 0.08, 0)
    statusRef.Text = "VexVoid"
    statusRef.Font = Enum.Font.GothamBold
    statusRef.TextColor3 = Color3.fromRGB(180, 60, 255)
    statusRef.BackgroundTransparency = 0.4
    statusRef.BackgroundColor3 = Color3.fromRGB(28, 20, 42)
    statusRef.TextScaled = true

    local titleCorner = Instance.new("UICorner", statusRef)
    titleCorner.CornerRadius = UDim.new(0, 6)

    btnAutoGrab = Instance.new("TextButton", frame)
    btnAutoGrab.Size = UDim2.new(0.85, 0, 0.44, 0)
    btnAutoGrab.Position = UDim2.new(0.075, 0, 0.46, 0)
    btnAutoGrab.Text = "✊ Auto-Grab OFF"
    btnAutoGrab.Font = Enum.Font.GothamBold
    btnAutoGrab.TextColor3 = Color3.fromRGB(180, 60, 255)
    btnAutoGrab.BackgroundColor3 = Color3.fromRGB(35, 25, 50)
    btnAutoGrab.TextScaled = true

    local btnCorner = Instance.new("UICorner", btnAutoGrab)
    btnCorner.CornerRadius = UDim.new(0, 6)

    local btnStroke = Instance.new("UIStroke", btnAutoGrab)
    btnStroke.Thickness = 1.5
    btnStroke.Color = Color3.fromRGB(160, 40, 255)

    _G.__VexVoidPanelGrab = frame

    -- Estado visual del botón según autoGrabOn
    ActualizarPanelGrab = function()
        if not btnAutoGrab then return end
        if autoGrabOn then
            btnAutoGrab.Text = "✊ Auto-Grab ON"
            btnAutoGrab.BackgroundColor3 = Color3.fromRGB(120, 25, 200)
            statusRef.Text = "VexVoid"
        else
            btnAutoGrab.Text = "✊ Auto-Grab OFF"
            btnAutoGrab.BackgroundColor3 = Color3.fromRGB(35, 25, 50)
        end
    end

    -- Bucle de animación de colores pulsantes (throttle ~30 Hz)
    local VIOLET_BRIGHT = Color3.fromRGB(175, 45, 255)
    local VIOLET_DEEP = Color3.fromRGB(95, 15, 175)
    local WHITE_BRIGHT = Color3.fromRGB(255, 255, 255)
    local ultimoGlow = 0

    animGlowConn = Registrar(RunService.RenderStepped:Connect(function()
        if not gui or not gui.Parent then
            if animGlowConn then animGlowConn:Disconnect() end
            return
        end

        local now = tick()
        if now - ultimoGlow < (1 / 30) then return end
        ultimoGlow = now

        local t = now
        local waveTitle = (math.sin(t * 3.5) + 1) / 2
        local wavePulse = (math.sin(t * 5.0) + 1) / 2

        statusRef.TextColor3 = VIOLET_BRIGHT:Lerp(WHITE_BRIGHT, waveTitle)

        frameStroke.Color = VIOLET_DEEP:Lerp(VIOLET_BRIGHT, wavePulse)
        frameStroke.Thickness = 2 + (wavePulse * 1.5)

        if autoGrabOn then
            btnAutoGrab.TextColor3 = WHITE_BRIGHT
            btnStroke.Color = WHITE_BRIGHT:Lerp(VIOLET_BRIGHT, wavePulse * 0.4)
        else
            btnAutoGrab.TextColor3 = VIOLET_BRIGHT:Lerp(WHITE_BRIGHT, wavePulse)
            btnStroke.Color = VIOLET_DEEP:Lerp(VIOLET_BRIGHT, wavePulse)
        end
    end))

    -- Click del panel (sin notificaciones)
    Registrar(btnAutoGrab.MouseButton1Click:Connect(function()
        SetAutoGrab(not autoGrabOn)
        SincronizarUIGrab()
    end))

    ActualizarPanelGrab()
end)
if not okPanel then MostrarError("Panel AUTO-GRAB", errPanel) end

-- ============================================================
-- 🔄 SINCRONIZAR TOGGLES (forward → definición real)
-- ============================================================
ActualizarCirculoTP = ActualizarCirculoTP or function() end
ActualizarCirculoSpin = ActualizarCirculoSpin or function() end
ActualizarPanelGrab = ActualizarPanelGrab or function() end

SincronizarUITP = function()
    pcall(function()
        if ToggleTP and ToggleTP.Set then
            sincronizandoTP = true
            ToggleTP:Set(TPWalkEnabled)
            sincronizandoTP = false
        end
    end)
    ActualizarCirculoTP()
end

SincronizarUISpin = function()
    pcall(function()
        if ToggleSpin and ToggleSpin.Set then
            sincronizandoSpin = true
            ToggleSpin:Set(SpinEnabled)
            sincronizandoSpin = false
        end
    end)
    ActualizarCirculoSpin()
end

SincronizarUIGrab = function()
    pcall(function()
        if ToggleGrab and ToggleGrab.Set then
            sincronizandoGrab = true
            ToggleGrab:Set(autoGrabOn)
            sincronizandoGrab = false
        end
    end)
    ActualizarPanelGrab()
end

-- ============================================================
-- 🔄 RESPAWN / LIMPIEZA
-- ============================================================
Registrar(LocalPlayer.CharacterAdded:Connect(function()
    cachedGrabBtn = nil
    task.defer(function()
        if not getgenv().TPWalkEnabled then RestaurarMovimiento() end
    end)
    task.defer(function()
        task.wait(0.3)
        if not getgenv().SpinEnabled then RestaurarGiro() end
    end)
end))

Registrar(LocalPlayer.CharacterRemoving:Connect(function()
    cachedGrabBtn = nil
end))

print("✅ VexVoid Hub v1.9 | TPWALK + SPIN 250 rad/s + AUTO-GRAB 5 clics/frame fijos | Author Ezequiel")
