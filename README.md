--[[ TPS Street Soccer — Follow Ball
     Delta Executor · red/black · FFH4X
     LeftAlt = toggle | minimizar → bola, click restaura ]]

if getgenv().StreetSoccer and getgenv().StreetSoccer.Destroy then
    pcall(getgenv().StreetSoccer.Destroy)
end

local Players = game:GetService("Players")
local UIS     = game:GetService("UserInputService")
local TS      = game:GetService("TweenService")
local LP      = Players.LocalPlayer

local CFG = {
    BallNames = { "Ball", "SoccerBall", "Football", "Soccer", "MainBall", "BallMain" },
    StopDist  = 2.5,
    ToggleKey = Enum.KeyCode.LeftAlt,
    LogoID    = 127148146413919,
}
local S = {
    Follow = false, Stop = false, Minimized = false,
    BallDist = -1, BallName = "—",
    Drags = 0,
}
local SIZES = {
    full = UDim2.fromOffset(260, 190),
    mini = UDim2.fromOffset(52, 52),
}
local C = {
    Bg = Color3.fromRGB(8,8,10), Bg2 = Color3.fromRGB(28,28,34), Bg3 = Color3.fromRGB(42,42,50),
    Acc = Color3.fromRGB(230,40,55), Acc2 = Color3.fromRGB(160,20,30),
    Stroke = Color3.fromRGB(55,55,65), Text = Color3.fromRGB(240,240,245),
    Dim = Color3.fromRGB(140,140,150), W = Color3.fromRGB(255,255,255), Black = Color3.fromRGB(0,0,0),
}

-- ============ GUI ============
local gui = Instance.new("ScreenGui")
gui.Name = "StreetSoccer"; gui.ResetOnSpawn = false; gui.IgnoreGuiInset = true
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
pcall(function() gui.Parent = (gethui and gethui()) or game:GetService("CoreGui") end)
if not gui.Parent then gui.Parent = LP:WaitForChild("PlayerGui") end

local main = Instance.new("Frame", gui)
main.Size = SIZES.full
main.Position = UDim2.new(0, 20, 0, 20)
main.BackgroundColor3 = C.Bg
main.BorderSizePixel = 0
main.ClipsDescendants = true
main.ZIndex = 10
Instance.new("UICorner", main).CornerRadius = UDim.new(0, 12)
local stk = Instance.new("UIStroke", main); stk.Color = C.Stroke; stk.Thickness = 1

local wm = Instance.new("ImageLabel", main)
wm.Size = UDim2.fromOffset(160, 160)
wm.Position = UDim2.new(0.5, -80, 0.5, -80)
wm.BackgroundTransparency = 1
wm.Image = "rbxassetid://" .. CFG.LogoID
wm.ImageTransparency = 0.95
wm.ScaleType = Enum.ScaleType.Fit
wm.ZIndex = 1
wm.Active = false

local header = Instance.new("Frame", main)
header.Size = UDim2.new(1, 0, 0, 40)
header.BackgroundColor3 = C.Acc
header.BorderSizePixel = 0
header.ZIndex = 11
header.Active = false

local logo = Instance.new("ImageLabel", header)
logo.Size = UDim2.fromOffset(24, 24)
logo.Position = UDim2.new(0, 8, 0.5, -12)
logo.BackgroundTransparency = 1
logo.Image = "rbxassetid://" .. CFG.LogoID
logo.ScaleType = Enum.ScaleType.Fit
logo.ZIndex = 12
logo.Active = false

local title = Instance.new("TextLabel", header)
title.Size = UDim2.new(1, -110, 1, 0)
title.Position = UDim2.new(0, 38, 0, 0)
title.BackgroundTransparency = 1
title.Text = "STREET SOCCER"
title.TextColor3 = C.W
title.Font = Enum.Font.GothamBold
title.TextSize = 12
title.TextXAlignment = Enum.TextXAlignment.Left
title.ZIndex = 12
title.Active = false

local minBtn = Instance.new("TextButton", header)
minBtn.Size = UDim2.fromOffset(24, 24)
minBtn.Position = UDim2.new(1, -58, 0.5, -12)
minBtn.BackgroundColor3 = C.Black
minBtn.BackgroundTransparency = 0.5
minBtn.Text = "–"
minBtn.TextColor3 = C.W
minBtn.Font = Enum.Font.GothamBold
minBtn.TextSize = 16
minBtn.BorderSizePixel = 0
minBtn.ZIndex = 25
Instance.new("UICorner", minBtn).CornerRadius = UDim.new(0, 6)

local xBtn = Instance.new("TextButton", header)
xBtn.Size = UDim2.fromOffset(24, 24)
xBtn.Position = UDim2.new(1, -30, 0.5, -12)
xBtn.BackgroundColor3 = C.Black
xBtn.BackgroundTransparency = 0.5
xBtn.Text = "×"
xBtn.TextColor3 = C.W
xBtn.Font = Enum.Font.GothamBold
xBtn.TextSize = 17
xBtn.BorderSizePixel = 0
xBtn.ZIndex = 25
Instance.new("UICorner", xBtn).CornerRadius = UDim.new(0, 6)

local dragHandle = Instance.new("Frame", header)
dragHandle.Size = UDim2.new(1, -64, 1, 0)
dragHandle.BackgroundTransparency = 1
dragHandle.Active = true
dragHandle.ZIndex = 15

local miniLogo = Instance.new("ImageLabel", main)
miniLogo.Size = UDim2.fromOffset(44, 44)
miniLogo.Position = UDim2.new(0.5, -22, 0.5, -22)
miniLogo.BackgroundTransparency = 1
miniLogo.Image = "rbxassetid://" .. CFG.LogoID
miniLogo.ScaleType = Enum.ScaleType.Fit
miniLogo.Visible = false
miniLogo.Active = true
miniLogo.ZIndex = 30

local miniBase = miniLogo.Position
task.spawn(function()
    local up = UDim2.new(miniBase.X.Scale, miniBase.X.Offset, miniBase.Y.Scale, miniBase.Y.Offset - 2)
    local dn = UDim2.new(miniBase.X.Scale, miniBase.X.Offset, miniBase.Y.Scale, miniBase.Y.Offset + 2)
    while miniLogo.Parent do
        if miniLogo.Visible then
            local t1 = TS:Create(miniLogo, TweenInfo.new(1.4, Enum.EasingStyle.Sine), {Position = up})
            t1:Play(); t1.Completed:Wait()
            if not miniLogo.Parent or not miniLogo.Visible then task.wait(0.1); continue end
            local t2 = TS:Create(miniLogo, TweenInfo.new(1.4, Enum.EasingStyle.Sine), {Position = dn})
            t2:Play(); t2.Completed:Wait()
        else
            task.wait(0.2)
        end
    end
end)

local body = Instance.new("Frame", main)
body.Size = UDim2.new(1, -16, 1, -52)
body.Position = UDim2.new(0, 8, 0, 44)
body.BackgroundTransparency = 1
body.ZIndex = 11

-- follow toggle
local followBtn = Instance.new("TextButton", body)
followBtn.Size = UDim2.new(1, 0, 0, 30)
followBtn.Position = UDim2.new(0, 0, 0, 0)
followBtn.BackgroundColor3 = C.Bg2
followBtn.Text = ""
followBtn.BorderSizePixel = 0
followBtn.ZIndex = 13
Instance.new("UICorner", followBtn).CornerRadius = UDim.new(0, 6)

local followLbl = Instance.new("TextLabel", followBtn)
followLbl.Size = UDim2.new(1, -40, 1, 0)
followLbl.Position = UDim2.new(0, 12, 0, 0)
followLbl.BackgroundTransparency = 1
followLbl.Text = "FOLLOW BALL"
followLbl.TextColor3 = C.Text
followLbl.Font = Enum.Font.GothamBold
followLbl.TextSize = 12
followLbl.TextXAlignment = Enum.TextXAlignment.Left
followLbl.ZIndex = 14

local followDot = Instance.new("TextLabel", followBtn)
followDot.Size = UDim2.fromOffset(24, 30)
followDot.Position = UDim2.new(1, -30, 0, 0)
followDot.BackgroundTransparency = 1
followDot.Text = "●"
followDot.TextColor3 = C.Bg3
followDot.Font = Enum.Font.GothamBold
followDot.TextSize = 16
followDot.ZIndex = 14

followBtn.MouseButton1Click:Connect(function()
    S.Follow = not S.Follow
    followDot.TextColor3 = S.Follow and C.Acc or C.Bg3
end)

-- stop input
local stopBox = Instance.new("TextBox", body)
stopBox.Size = UDim2.new(0.5, -3, 0, 24)
stopBox.Position = UDim2.new(0, 2, 0, 36)
stopBox.BackgroundColor3 = C.Bg2
stopBox.Text = tostring(CFG.StopDist)
stopBox.PlaceholderText = "stop"
stopBox.TextColor3 = C.Acc
stopBox.Font = Enum.Font.GothamBold
stopBox.TextSize = 11
stopBox.BorderSizePixel = 0
stopBox.ClearTextOnFocus = false
stopBox.PlaceholderColor3 = C.Dim
stopBox.ZIndex = 13
Instance.new("UICorner", stopBox).CornerRadius = UDim.new(0, 6)
stopBox.FocusLost:Connect(function()
    local n = tonumber(stopBox.Text)
    CFG.StopDist = n and math.clamp(n, 0, 20) or CFG.StopDist
    stopBox.Text = tostring(CFG.StopDist)
end)

local keyLbl = Instance.new("TextLabel", body)
keyLbl.Size = UDim2.new(0.5, -3, 0, 24)
keyLbl.Position = UDim2.new(0.5, 1, 0, 36)
keyLbl.BackgroundTransparency = 1
keyLbl.Text = "LeftAlt = toggle"
keyLbl.TextColor3 = C.Dim
keyLbl.Font = Enum.Font.Gotham
keyLbl.TextSize = 10
keyLbl.TextXAlignment = Enum.TextXAlignment.Left
keyLbl.ZIndex = 13

local statusLbl = Instance.new("TextLabel", body)
statusLbl.Size = UDim2.new(1, 0, 0, 16)
statusLbl.Position = UDim2.new(0, 0, 0, 66)
statusLbl.BackgroundTransparency = 1
statusLbl.Text = "● IDLE"
statusLbl.TextColor3 = C.Acc
statusLbl.Font = Enum.Font.GothamBold
statusLbl.TextSize = 11
statusLbl.TextXAlignment = Enum.TextXAlignment.Left
statusLbl.ZIndex = 13

local infoLbl = Instance.new("TextLabel", body)
infoLbl.Size = UDim2.new(1, 0, 0, 14)
infoLbl.Position = UDim2.new(0, 0, 0, 84)
infoLbl.BackgroundTransparency = 1
infoLbl.Text = "ball: — · dist: —"
infoLbl.TextColor3 = C.Dim
infoLbl.Font = Enum.Font.Gotham
infoLbl.TextSize = 10
infoLbl.TextXAlignment = Enum.TextXAlignment.Left
infoLbl.ZIndex = 13

-- ============ BALL FINDER ============
local ballCache, ballCacheTime = nil, 0

local function partOf(o)
    if not o then return nil end
    if o:IsA("BasePart") then return o end
    if o:IsA("Model") then
        return o.PrimaryPart or o:FindFirstChildWhichIsA("BasePart", true)
    end
end

local function rawFindBall()
    for _, name in ipairs(CFG.BallNames) do
        local b = workspace:FindFirstChild(name, true)
        local p = partOf(b)
        if p then return p end
    end
    local cands = {}
    for _, d in ipairs(workspace:GetDescendants()) do
        if d:IsA("BasePart") then
            local n = d.Name:lower()
            if n:find("ball") and not n:find("trail")
            and not n:find("effect") and not n:find("particle") then
                table.insert(cands, d)
            end
        end
    end
    if #cands == 0 then return nil end
    if #cands == 1 then return cands[1] end
    local char = LP.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    if not hrp then return cands[1] end
    local best, bestD
    for _, c in ipairs(cands) do
        local dd = (c.Position - hrp.Position).Magnitude
        if not bestD or dd < bestD then best, bestD = c, dd end
    end
    return best
end

local function getBall()
    if ballCache and ballCache.Parent and (os.clock() - ballCacheTime) < 1 then
        return ballCache
    end
    ballCache = rawFindBall()
    ballCacheTime = os.clock()
    return ballCache
end

-- ============ FOLLOW LOOP ============
task.spawn(function()
    while not S.Stop do
        if S.Follow then
            local char = LP.Character
            local hum = char and char:FindFirstChildOfClass("Humanoid")
            local hrp = char and char:FindFirstChild("HumanoidRootPart")
            if hum and hrp then
                local ball = getBall()
                if ball then
                    local d = (ball.Position - hrp.Position).Magnitude
                    S.BallDist = d
                    S.BallName = ball.Name
                    if d > CFG.StopDist then
                        hum:MoveTo(ball.Position)
                    end
                else
                    S.BallDist = -1
                    S.BallName = "—"
                end
            end
        end
        task.wait(0.05)
    end
end)

-- ============ MINIMIZE / RESTORE ============
local function minimize()
    S.Minimized = true
    main.Size = SIZES.mini
    header.Visible = false
    body.Visible = false
    wm.Visible = false
    miniLogo.Visible = true
end

local function restore()
    S.Minimized = false
    main.Size = SIZES.full
    header.Visible = true
    body.Visible = true
    wm.Visible = true
    miniLogo.Visible = false
end

minBtn.MouseButton1Click:Connect(minimize)

-- ============ UI LOOP ============
task.spawn(function()
    while gui.Parent do
        if S.Follow then
            statusLbl.Text = "● FOLLOWING"
            statusLbl.TextColor3 = C.Acc
        else
            statusLbl.Text = "● IDLE"
            statusLbl.TextColor3 = C.Dim
        end
        local ds = S.BallDist >= 0 and string.format("%.1f", S.BallDist) or "—"
        infoLbl.Text = "ball: " .. S.BallName .. " · dist: " .. ds
        task.wait(0.15)
    end
end)

-- ============ DRAG ============
local drag = false
local dragStartMouse = nil
local dragStartPos = nil
local miniStartMouse, miniStartTime

local function beginDrag(input)
    drag = true
    dragStartMouse = input.Position
    dragStartPos = main.Position
    S.Drags += 1
end

dragHandle.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        beginDrag(input)
    end
end)

miniLogo.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        beginDrag(input)
        miniStartMouse = input.Position
        miniStartTime = os.clock()
    end
end)

miniLogo.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        local moved = miniStartMouse and (input.Position - miniStartMouse).Magnitude > 5
        if not moved and miniStartTime and os.clock() - miniStartTime < 0.5 then
            restore()
        end
        miniStartMouse = nil
        miniStartTime = nil
    end
end)

UIS.InputChanged:Connect(function(i)
    if not drag then return end
    if i.UserInputType ~= Enum.UserInputType.MouseMovement
    and i.UserInputType ~= Enum.UserInputType.Touch then return end
    local d = i.Position - dragStartMouse
    main.Position = UDim2.new(
        dragStartPos.X.Scale, dragStartPos.X.Offset + d.X,
        dragStartPos.Y.Scale, dragStartPos.Y.Offset + d.Y
    )
end)

UIS.InputEnded:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1
    or i.UserInputType == Enum.UserInputType.Touch then
        drag = false
    end
end)

UIS.InputBegan:Connect(function(i, gp)
    if gp then return end
    if i.KeyCode == CFG.ToggleKey then
        S.Follow = not S.Follow
        followDot.TextColor3 = S.Follow and C.Acc or C.Bg3
    end
end)

local function destroy()
    S.Stop = true
    pcall(function() gui:Destroy() end)
    getgenv().StreetSoccer = nil
end
xBtn.MouseButton1Click:Connect(destroy)

getgenv().StreetSoccer = { State = S, Config = CFG, Destroy = destroy }
