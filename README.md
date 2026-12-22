
-- =========================================================
-- TR1CKSTERS HUB | NEON EDITION
-- THE CHOSEN ONE
-- SINGLE LOCAL SCRIPT | NEON MAKEOVER
-- =========================================================

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local Player = Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")

-- =========================================================
-- CLEANUP
-- =========================================================

if typeof(_G.TR1CKSTERS_CLEANUP) == "function" then
    pcall(_G.TR1CKSTERS_CLEANUP)
end

local Alive = true
local Connections = {}
local Gui
local CameraConn
local DiedConn
local CharToken = 0

local function Track(connection)
    Connections[#Connections + 1] = connection
    return connection
end

local function Cleanup()
    if not Alive then return end

    Alive = false
    CharToken += 1

    for _, connection in ipairs(Connections) do
        pcall(function()
            connection:Disconnect()
        end)
    end
    table.clear(Connections)

    if CameraConn then
        pcall(function() CameraConn:Disconnect() end)
        CameraConn = nil
    end

    if DiedConn then
        pcall(function() DiedConn:Disconnect() end)
        DiedConn = nil
    end

    if Gui then
        local gui = Gui
        Gui = nil
        pcall(function() gui:Destroy() end)
    end

    if _G.TR1CKSTERS_CLEANUP == Cleanup then
        _G.TR1CKSTERS_CLEANUP = nil
    end
end

_G.TR1CKSTERS_CLEANUP = Cleanup

-- =========================================================
-- CONFIG
-- =========================================================

local CONFIG = {
    FreezeDelay = 0.3,
    FreezeCheckInterval = 0.05,
    FreezeReportCooldown = 1,
    FreezeSustainedDelay = 2,
    FreezeSpeedThreshold = 1,
    FreezeVelocityThreshold = 2,
    FreezeMaxSampleGap = 0.25,
    MoveIntentThreshold = 0.1,
    ObstacleRayLength = 3.5,

    FlingLimit = 100,
    FlingCheckInterval = 0.1,

    GlitchDistance = 50,
    GlitchCheckInterval = 0.2,

    UIRefreshInterval = 0.25,
}

local AntiNames = {
    "Anti Freeze",
    "Anti Fling",
    "Anti Glitch",
}

local AttributeNames = {
    ["Anti Freeze"] = "AntiFreezeStatus",
    ["Anti Fling"] = "AntiFlingStatus",
    ["Anti Glitch"] = "AntiGlitchStatus",
}

local FeatureAccum = {
    ["Anti Freeze"] = "Freeze",
    ["Anti Fling"] = "Fling",
    ["Anti Glitch"] = "Glitch",
}

local Enabled = {
    ["Anti Freeze"] = false,
    ["Anti Fling"] = false,
    ["Anti Glitch"] = false,
}

local Status = {}

for _, name in ipairs(AntiNames) do
    Status[name] = { Text = "OFF", At = nil }
end

local FreezeIgnoredStates = {
    [Enum.HumanoidStateType.Jumping] = true,
    [Enum.HumanoidStateType.Freefall] = true,
    [Enum.HumanoidStateType.Landed] = true,
    [Enum.HumanoidStateType.Climbing] = true,
    [Enum.HumanoidStateType.Swimming] = true,
    [Enum.HumanoidStateType.Flying] = true,
}

-- =========================================================
-- STATE
-- =========================================================

local Character
local Humanoid
local RootPart

local PreviousFreezePosition
local PreviousGlitchPosition

local StuckTime = 0
local LastFreezeReport = 0

local Accum = {
    Freeze = 0,
    Fling = 0,
    Glitch = 0,
    UI = 0,
}

local RayParams = RaycastParams.new()
RayParams.FilterType = Enum.RaycastFilterType.Exclude

-- =========================================================
-- NEON COLOR PALETTE
-- =========================================================

local NEON_BLUE = Color3.fromRGB(0, 190, 255)
local NEON_PINK = Color3.fromRGB(255, 25, 190)
local NEON_RED = Color3.fromRGB(255, 25, 45)
local NEON_GREEN = Color3.fromRGB(0, 255, 90)

local BRIGHT_WHITE = Color3.fromRGB(255, 255, 255)
local BRIGHT_BLACK = Color3.fromRGB(0, 0, 0)

local DARK_TEXT = Color3.fromRGB(15, 15, 25)
local MUTED = Color3.fromRGB(65, 65, 80)

-- Existing color names retained for the GUI code.
local BLACK = BRIGHT_BLACK
local PANEL = BRIGHT_WHITE
local WHITE = DARK_TEXT
local PURPLE = NEON_BLUE
local ACTIVE = NEON_GREEN
local INACTIVE = NEON_PINK

-- =========================================================
-- BLACK OUTLINE HELPER
-- =========================================================

local function AddBlackOutline(object, thickness)
    local stroke = Instance.new("UIStroke")
    stroke.Color = BRIGHT_BLACK
    stroke.Thickness = thickness or 2
    stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    stroke.Parent = object
    return stroke
end

-- =========================================================
-- STATE HELPERS
-- =========================================================

local function IsCharacterValid()
    return Character ~= nil
        and Humanoid ~= nil
        and RootPart ~= nil
        and Character.Parent ~= nil
        and Humanoid.Parent ~= nil
        and RootPart.Parent ~= nil
        and Humanoid.Health > 0
end

local function SetStatus(name, text, timed)
    local entry = Status[name]

    if not timed and entry.At == nil and entry.Text == text then
        return
    end

    entry.Text = text
    entry.At = timed and os.clock() or nil

    if Gui then
        Gui:SetAttribute(AttributeNames[name], text)
    end
end

local function ResetStatuses()
    for _, name in ipairs(AntiNames) do
        SetStatus(name, Enabled[name] and "Monitoring" or "OFF", false)
    end
end

local function ResetFreezeState()
    StuckTime = 0
    PreviousFreezePosition = nil
end

local function ResetDetectionState()
    ResetFreezeState()
    PreviousGlitchPosition = nil
    LastFreezeReport = 0

    for key in pairs(Accum) do
        Accum[key] = 0
    end

    ResetStatuses()
end

-- =========================================================
-- CHARACTER SETUP
-- =========================================================

local function ClearCharacter()
    if DiedConn then
        DiedConn:Disconnect()
        DiedConn = nil
    end

    Character = nil
    Humanoid = nil
    RootPart = nil
    RayParams.FilterDescendantsInstances = {}
    ResetDetectionState()
end

local function SetupCharacter(char)
    if not Alive then return end

    CharToken += 1
    local token = CharToken

    ClearCharacter()

    local hum = char:WaitForChild("Humanoid", 10)
    local root = char:WaitForChild("HumanoidRootPart", 10)

    if not Alive or token ~= CharToken or not hum or not root or not char.Parent then
        return
    end

    Character = char
    Humanoid = hum
    RootPart = root
    RayParams.FilterDescendantsInstances = { char }
    ResetDetectionState()

    DiedConn = hum.Died:Connect(function()
        if token == CharToken then
            ClearCharacter()
        end
    end)
end

Track(Player.CharacterAdded:Connect(SetupCharacter))

Track(Player.CharacterRemoving:Connect(function()
    CharToken += 1
    ClearCharacter()
end))

if Player.Character then
    task.spawn(SetupCharacter, Player.Character)
end

-- =========================================================
-- MANUAL RESET
-- =========================================================

local function ResetCharacter()
    if not IsCharacterValid() then
        return false
    end

    Humanoid.Health = 0
    return true
end

-- =========================================================
-- REMOVE OLD GUI
-- =========================================================

local old = PlayerGui:FindFirstChild("TR1CKSTERS_HUB")

if old then
    old:Destroy()
end

-- =========================================================
-- GUI ROOT
-- =========================================================

Gui = Instance.new("ScreenGui")
Gui.Name = "TR1CKSTERS_HUB"
Gui.ResetOnSpawn = false
Gui.IgnoreGuiInset = true
Gui.Parent = PlayerGui

Track(Gui.Destroying:Connect(function()
    Cleanup()
end))

local function AddTextConstraint(label, minSize, maxSize)
    label.TextScaled = true

    local constraint = Instance.new("UITextSizeConstraint")
    constraint.MinTextSize = minSize
    constraint.MaxTextSize = maxSize
    constraint.Parent = label
end

-- =========================================================
-- MAIN WINDOW
-- =========================================================

local Main = Instance.new("Frame")
Main.Name = "MainPanel"
Main.AnchorPoint = Vector2.new(0.5, 0.5)
Main.Size = UDim2.fromOffset(650, 470)
Main.Position = UDim2.fromScale(0.5, 0.5)
Main.BackgroundColor3 = BRIGHT_WHITE
Main.BorderSizePixel = 0
Main.Parent = Gui

local Scale = Instance.new("UIScale")
Scale.Parent = Main

local function UpdateScale()
    local camera = workspace.CurrentCamera
    if not camera then return end

    local size = camera.ViewportSize

    Scale.Scale = math.clamp(
        math.min(size.X / 690, size.Y / 510),
        0.4,
        1
    )
end

local function BindCamera()
    if CameraConn then
        CameraConn:Disconnect()
        CameraConn = nil
    end

    UpdateScale()

    local camera = workspace.CurrentCamera
    if camera then
        CameraConn = camera:GetPropertyChangedSignal("ViewportSize"):Connect(UpdateScale)
    end
end

BindCamera()
Track(workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(BindCamera))

local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0, 13)
MainCorner.Parent = Main

AddBlackOutline(Main, 4)

-- =========================================================
-- SIDEBAR
-- =========================================================

local Sidebar = Instance.new("Frame")
Sidebar.Size = UDim2.new(0.2, 0, 1, 0)
Sidebar.BackgroundColor3 = BRIGHT_WHITE
Sidebar.BorderSizePixel = 0
Sidebar.Parent = Main

local SidebarCorner = Instance.new("UICorner")
SidebarCorner.CornerRadius = UDim.new(0, 13)
SidebarCorner.Parent = Sidebar

AddBlackOutline(Sidebar, 3)

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -10, 0, 45)
Title.Position = UDim2.new(0, 5, 0, 8)
Title.BackgroundTransparency = 1
Title.Text = "TR1CKSTERS"
Title.TextColor3 = NEON_BLUE
Title.Font = Enum.Font.GothamBold
Title.TextSize = 21
Title.Active = true
Title.Parent = Sidebar
AddTextConstraint(Title, 10, 21)

local Avatar = Instance.new("ImageLabel")
Avatar.AnchorPoint = Vector2.new(0.5, 0)
Avatar.Size = UDim2.fromOffset(65, 65)
Avatar.Position = UDim2.new(0.5, 0, 0, 60)
Avatar.BackgroundColor3 = NEON_PINK
Avatar.Image = ""
Avatar.Parent = Sidebar

local AvatarCorner = Instance.new("UICorner")
AvatarCorner.CornerRadius = UDim.new(1, 0)
AvatarCorner.Parent = Avatar

AddBlackOutline(Avatar, 3)

task.spawn(function()
    local ok, image = pcall(function()
        return Players:GetUserThumbnailAsync(
            Player.UserId,
            Enum.ThumbnailType.HeadShot,
            Enum.ThumbnailSize.Size150x150
        )
    end)

    if ok and Alive and Avatar.Parent then
        Avatar.Image = image
    end
end)

local Username = Instance.new("TextLabel")
Username.Size = UDim2.new(1, -10, 0, 25)
Username.Position = UDim2.new(0, 5, 0, 130)
Username.BackgroundTransparency = 1
Username.Text = Player.Name
Username.TextColor3 = DARK_TEXT
Username.Font = Enum.Font.GothamSemibold
Username.TextSize = 13
Username.Parent = Sidebar
AddTextConstraint(Username, 8, 13)

-- =========================================================
-- WINDOW DRAGGING
-- =========================================================

local dragging = false
local dragStart
local startPos

Track(Title.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then

        dragging = true
        dragStart = input.Position
        startPos = Main.Position

        local changed
        changed = input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
                changed:Disconnect()
            end
        end)
    end
end))

Track(UIS.InputChanged:Connect(function(input)
    if not dragging or not dragStart or not startPos or not Gui then return end

    if input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch then

        local screen = Gui.AbsoluteSize
        if screen.X <= 0 or screen.Y <= 0 then return end

        local delta = input.Position - dragStart

        Main.Position = UDim2.new(
            math.clamp(startPos.X.Scale + delta.X / screen.X, 0.05, 0.95),
            startPos.X.Offset,
            math.clamp(startPos.Y.Scale + delta.Y / screen.Y, 0.05, 0.95),
            startPos.Y.Offset
        )
    end
end))

-- =========================================================
-- ANTI BUTTON SCROLL
-- =========================================================

local ScrollFrame = Instance.new("ScrollingFrame")
ScrollFrame.Name = "Buttons"
ScrollFrame.Size = UDim2.new(1, -20, 0, 260)
ScrollFrame.Position = UDim2.new(0, 10, 0, 165)
ScrollFrame.BackgroundTransparency = 1
ScrollFrame.BorderSizePixel = 0
ScrollFrame.ScrollBarThickness = 3
ScrollFrame.ScrollBarImageColor3 = NEON_BLUE
ScrollFrame.AutomaticCanvasSize = Enum.AutomaticSize.Y
ScrollFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
ScrollFrame.Parent = Sidebar

local ListLayout = Instance.new("UIListLayout")
ListLayout.Padding = UDim.new(0, 8)
ListLayout.SortOrder = Enum.SortOrder.LayoutOrder
ListLayout.Parent = ScrollFrame

-- =========================================================
-- CONTENT AREA
-- =========================================================

local Content = Instance.new("Frame")
Content.Size = UDim2.new(0.8, -20, 1, -30)
Content.Position = UDim2.new(0.2, 10, 0, 15)
Content.BackgroundTransparency = 1
Content.Parent = Main

local Tabs = Instance.new("Frame")
Tabs.Size = UDim2.new(1, 0, 0, 42)
Tabs.BackgroundColor3 = BRIGHT_WHITE
Tabs.BorderSizePixel = 0
Tabs.Parent = Content

local TabsCorner = Instance.new("UICorner")
TabsCorner.CornerRadius = UDim.new(0, 8)
TabsCorner.Parent = Tabs

AddBlackOutline(Tabs, 2)

local TabLayout = Instance.new("UIListLayout")
TabLayout.FillDirection = Enum.FillDirection.Horizontal
TabLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
TabLayout.SortOrder = Enum.SortOrder.LayoutOrder
TabLayout.Parent = Tabs

local TabContent = Instance.new("Frame")
TabContent.Size = UDim2.new(1, 0, 1, -105)
TabContent.Position = UDim2.new(0, 0, 0, 55)
TabContent.BackgroundTransparency = 1
TabContent.Parent = Content

local Panels = {}

local function MakePanel(name)
    local panel = Instance.new("Frame")
    panel.Name = name
    panel.Size = UDim2.new(1, 0, 1, 0)
    panel.BackgroundTransparency = 1
    panel.Visible = false
    panel.Parent = TabContent

    local layout = Instance.new("UIListLayout")
    layout.Padding = UDim.new(0, 8)
    layout.SortOrder = Enum.SortOrder.LayoutOrder
    layout.Parent = panel

    Panels[name] = panel
    return panel
end

local HomePanel = MakePanel("Home")
local SettingsPanel = MakePanel("Settings")
local AboutPanel = MakePanel("About")

local function MakeInfo(parent, title, description, order, height)
    height = height or 110

    local box = Instance.new("Frame")
    box.Size = UDim2.new(1, 0, 0, height)
    box.BackgroundColor3 = BRIGHT_WHITE
    box.BorderSizePixel = 0
    box.LayoutOrder = order or 1
    box.Parent = parent

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = box

    AddBlackOutline(box, 2)

    local heading = Instance.new("TextLabel")
    heading.Size = UDim2.new(1, -20, 0, 35)
    heading.Position = UDim2.new(0, 10, 0, 5)
    heading.BackgroundTransparency = 1
    heading.Text = title
    heading.TextColor3 = NEON_BLUE
    heading.Font = Enum.Font.GothamBold
    heading.TextSize = 17
    heading.TextXAlignment = Enum.TextXAlignment.Left
    heading.Parent = box

    local desc = Instance.new("TextLabel")
    desc.Size = UDim2.new(1, -20, 0, height - 50)
    desc.Position = UDim2.new(0, 10, 0, 42)
    desc.BackgroundTransparency = 1
    desc.Text = description
    desc.TextColor3 = MUTED
    desc.Font = Enum.Font.Gotham
    desc.TextSize = 13
    desc.TextWrapped = true
    desc.TextXAlignment = Enum.TextXAlignment.Left
    desc.TextYAlignment = Enum.TextYAlignment.Top
    desc.Parent = box

    return box
end

MakeInfo(
    HomePanel,
    "Welcome to TR1CKSTERS HUB",
    "The Chosen One edition. Select an Anti feature from the sidebar.",
    1
)

MakeInfo(
    SettingsPanel,
    "Settings",
    "Version 1.9.0 | Client-side diagnostics and recovery utilities.",
    1
)

MakeInfo(
    SettingsPanel,
    "Diagnostic Limits",
    "Anti Freeze and Anti Glitch only report; they do not change your "
        .. "character or the game. Anti Freeze flags suspected lack of progress "
        .. "and cannot confirm a freeze; it ignores jumping, falling, climbing, "
        .. "swimming and walls it can see ahead. Anti Glitch reports position "
        .. "changes over 50 studs, which includes legitimate teleports. Anti "
        .. "Fling reports unusually high local velocity; it does not change "
        .. "your character's velocity or stop other players. Only the Manual "
        .. "Reset button resets your character.",
    2,
    210
)

MakeInfo(
    AboutPanel,
    "About TR1CKSTERS",
    "Created by TR1CKSTERS. Neon Edition.",
    1
)

-- =========================================================
-- LIVE STATUS BOX
-- =========================================================

local StatusBox = Instance.new("Frame")
StatusBox.Size = UDim2.new(1, 0, 0, 190)
StatusBox.BackgroundColor3 = BRIGHT_WHITE
StatusBox.BorderSizePixel = 0
StatusBox.LayoutOrder = 2
StatusBox.Parent = HomePanel

local StatusCorner = Instance.new("UICorner")
StatusCorner.CornerRadius = UDim.new(0, 8)
StatusCorner.Parent = StatusBox

AddBlackOutline(StatusBox, 2)

local StatusHeading = Instance.new("TextLabel")
StatusHeading.Size = UDim2.new(1, -20, 0, 28)
StatusHeading.Position = UDim2.new(0, 10, 0, 5)
StatusHeading.BackgroundTransparency = 1
StatusHeading.Text = "LIVE STATUS"
StatusHeading.TextColor3 = NEON_PINK
StatusHeading.Font = Enum.Font.GothamBold
StatusHeading.TextSize = 15
StatusHeading.TextXAlignment = Enum.TextXAlignment.Left
StatusHeading.Parent = StatusBox

local StatusLabel = Instance.new("TextLabel")
StatusLabel.Size = UDim2.new(1, -20, 1, -40)
StatusLabel.Position = UDim2.new(0, 10, 0, 35)
StatusLabel.BackgroundTransparency = 1
StatusLabel.Text = ""
StatusLabel.TextColor3 = DARK_TEXT
StatusLabel.Font = Enum.Font.Gotham
StatusLabel.TextSize = 13
StatusLabel.TextWrapped = true
StatusLabel.TextXAlignment = Enum.TextXAlignment.Left
StatusLabel.TextYAlignment = Enum.TextYAlignment.Top
StatusLabel.Parent = StatusBox

local function RefreshStatus()
    local lines = {}
    local valid = IsCharacterValid()

    for _, name in ipairs(AntiNames) do
        local entry = Status[name]
        local text

        if not Enabled[name] then
            text = "OFF"
        elseif not valid then
            text = "Waiting for character"
        elseif entry.At then
            text = entry.Text .. " (" .. math.floor(os.clock() - entry.At) .. "s ago)"
        else
            text = entry.Text
        end

        lines[#lines + 1] = name .. ": " .. text
    end

    StatusLabel.Text = table.concat(lines, "\n")
end

local function SelectTab(name)
    for panelName, panel in pairs(Panels) do
        panel.Visible = panelName == name
    end

    for _, child in ipairs(Tabs:GetChildren()) do
        if child:IsA("TextButton") then
            child.BackgroundColor3 =
                child.Name == name and NEON_BLUE or BRIGHT_WHITE

            child.TextColor3 =
                child.Name == name and BRIGHT_WHITE or DARK_TEXT
        end
    end
end

local function CreateTab(name)
    local button = Instance.new("TextButton")
    button.Name = name
    button.Size = UDim2.new(0, 90, 1, 0)
    button.BackgroundColor3 = BRIGHT_WHITE
    button.BorderSizePixel = 0
    button.Text = name
    button.TextColor3 = DARK_TEXT
    button.Font = Enum.Font.GothamBold
    button.TextSize = 12
    button.Parent = Tabs

    AddBlackOutline(button, 1)

    button.Activated:Connect(function()
        SelectTab(name)
    end)
end

CreateTab("Home")
CreateTab("Settings")
CreateTab("About")
SelectTab("Home")

-- =========================================================
-- TOGGLE LOGIC
-- =========================================================

local function SetEnabled(name, value)
    Enabled[name] = value
    Accum[FeatureAccum[name]] = 0

    if name == "Anti Freeze" then
        ResetFreezeState()
        LastFreezeReport = 0
    elseif name == "Anti Glitch" then
        PreviousGlitchPosition = nil
    end

    local entry = Status[name]
    entry.Text = ""
    entry.At = nil
    SetStatus(name, value and "Monitoring" or "OFF", false)

    RefreshStatus()
end

-- =========================================================
-- ANTI BUTTONS
-- =========================================================

for index, AntiName in ipairs(AntiNames) do
    local btn = Instance.new("TextButton")
    btn.Name = AntiName
    btn.Size = UDim2.new(1, -5, 0, 40)
    btn.BackgroundColor3 = INACTIVE
    btn.BorderSizePixel = 0
    btn.Text = AntiName .. "\n[OFF]"
    btn.TextColor3 = BRIGHT_WHITE
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 12
    btn.LayoutOrder = index
    btn.Parent = ScrollFrame
    AddTextConstraint(btn, 8, 12)

    local padding = Instance.new("UIPadding")
    padding.PaddingLeft = UDim.new(0, 16)
    padding.PaddingRight = UDim.new(0, 4)
    padding.Parent = btn

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = btn

    AddBlackOutline(btn, 2)

    local dot = Instance.new("Frame")
    dot.Size = UDim2.fromOffset(8, 8)
    dot.Position = UDim2.new(0, -12, 0.5, -4)
    dot.BackgroundColor3 = BRIGHT_BLACK
    dot.BorderSizePixel = 0
    dot.Parent = btn

    local dotCorner = Instance.new("UICorner")
    dotCorner.CornerRadius = UDim.new(1, 0)
    dotCorner.Parent = dot

    AddBlackOutline(dot, 1)

    local function UpdateButton()
        local enabled = Enabled[AntiName]

        btn.BackgroundColor3 = enabled and NEON_GREEN or NEON_PINK
        btn.TextColor3 = BRIGHT_BLACK

        dot.BackgroundColor3 = enabled
            and NEON_GREEN
            or NEON_RED

        btn.Text = AntiName .. "\n[" .. (enabled and "ON" or "OFF") .. "]"
    end

    btn.Activated:Connect(function()
        SetEnabled(AntiName, not Enabled[AntiName])
        UpdateButton()
    end)

    UpdateButton()
end

-- =========================================================
-- MANUAL RESET + INSTRUCTION TEXT
-- =========================================================

local ResetRow = Instance.new("Frame")
ResetRow.Name = "ManualResetRow"
ResetRow.Size = UDim2.new(1, 0, 0, 42)
ResetRow.Position = UDim2.new(0, 0, 1, -45)
ResetRow.BackgroundTransparency = 1
ResetRow.Parent = Content

local ResetBtn = Instance.new("TextButton")
ResetBtn.Name = "ManualReset"
ResetBtn.Size = UDim2.new(0.43, 0, 1, 0)
ResetBtn.Position = UDim2.new(0, 0, 0, 0)
ResetBtn.BackgroundColor3 = NEON_RED
ResetBtn.BorderSizePixel = 0
ResetBtn.Text = "MANUAL RESET"
ResetBtn.TextColor3 = BRIGHT_WHITE
ResetBtn.Font = Enum.Font.GothamBold
ResetBtn.TextSize = 14
ResetBtn.Parent = ResetRow

local ResetCorner = Instance.new("UICorner")
ResetCorner.CornerRadius = UDim.new(0, 8)
ResetCorner.Parent = ResetBtn

AddBlackOutline(ResetBtn, 2)

local ResetInstruction = Instance.new("TextLabel")
ResetInstruction.Name = "ResetInstruction"
ResetInstruction.Size = UDim2.new(0.55, 0, 1, 0)
ResetInstruction.Position = UDim2.new(0.45, 0, 0, 0)
ResetInstruction.BackgroundTransparency = 1
ResetInstruction.Text = "Only can be used while trying to walk while frozen"
ResetInstruction.TextColor3 = DARK_TEXT
ResetInstruction.Font = Enum.Font.GothamBold
ResetInstruction.TextSize = 11
ResetInstruction.TextWrapped = true
ResetInstruction.TextXAlignment = Enum.TextXAlignment.Left
ResetInstruction.TextYAlignment = Enum.TextYAlignment.Center
ResetInstruction.Parent = ResetRow

ResetBtn.Activated:Connect(function()
    ResetCharacter()
end)

-- =========================================================
-- SHARED DIAGNOSTIC HELPERS
-- =========================================================

local function GetPauseReason()
    if Humanoid.Sit then
        return "seated"
    end

    local reasons = {}

    if RootPart.Anchored then
        reasons[#reasons + 1] = "root anchored"
    end

    if Humanoid.WalkSpeed <= 0 then
        reasons[#reasons + 1] = "WalkSpeed is 0"
    end

    if Humanoid.PlatformStand then
        reasons[#reasons + 1] = "PlatformStand on"
    end

    local state = Humanoid:GetState()

    if state == Enum.HumanoidStateType.Physics
        or state == Enum.HumanoidStateType.Ragdoll
        or state == Enum.HumanoidStateType.FallingDown
        or state == Enum.HumanoidStateType.PlatformStanding then

        reasons[#reasons + 1] = "physics-controlled state"
    end

    if #reasons > 0 then
        return table.concat(reasons, ", ")
    end

    return nil
end

local function IsObstacleAhead()
    local direction = Humanoid.MoveDirection
    local flat = Vector3.new(direction.X, 0, direction.Z)

    if flat.Magnitude < 0.01 then
        return false
    end

    flat = flat.Unit

    local ray = flat * CONFIG.ObstacleRayLength
    local sideways = Vector3.new(-flat.Z, 0, flat.X)
    local origin = RootPart.Position

    for _, height in ipairs({ 1.5, 0, -1.5 }) do
        for _, side in ipairs({ -0.8, 0, 0.8 }) do
            local start = origin
                + Vector3.new(0, height, 0)
                + sideways * side

            local hit = workspace:Raycast(start, ray, RayParams)

            if hit and hit.Instance and hit.Instance.CanCollide then
                return true
            end
        end
    end

    return false
end

-- =========================================================
-- ANTI FREEZE
-- Report-only. Does not reset or move the character.
-- =========================================================

local function CheckFreeze(elapsed)
    if not Enabled["Anti Freeze"] or not IsCharacterValid() then
        ResetFreezeState()
        return
    end

    local pauseReason = GetPauseReason()

    if pauseReason then
        ResetFreezeState()
        SetStatus(
            "Anti Freeze",
            "Paused: " .. pauseReason .. " (not evaluating)",
            false
        )
        return
    elseif string.sub(Status["Anti Freeze"].Text, 1, 6) == "Paused" then
        SetStatus("Anti Freeze", "Monitoring", false)
    end

    local current = RootPart.Position
    local previous = PreviousFreezePosition
    PreviousFreezePosition = current

    if not previous then
        StuckTime = 0
        return
    end

    if elapsed > CONFIG.FreezeMaxSampleGap then
        StuckTime = 0
        return
    end

    if FreezeIgnoredStates[Humanoid:GetState()]
        or Humanoid.FloorMaterial == Enum.Material.Air then

        StuckTime = 0
        return
    end

    local wantsToMove = Humanoid.MoveDirection.Magnitude
        > CONFIG.MoveIntentThreshold

    if not wantsToMove then
        StuckTime = 0
        return
    end

    local movedSpeed = (current - previous).Magnitude / elapsed
    local physicsSpeed = RootPart.AssemblyLinearVelocity.Magnitude

    if movedSpeed < CONFIG.FreezeSpeedThreshold
        and physicsSpeed < CONFIG.FreezeVelocityThreshold then

        StuckTime += elapsed
    else
        StuckTime = 0
        return
    end

    if StuckTime >= CONFIG.FreezeDelay
        and os.clock() - LastFreezeReport >= CONFIG.FreezeReportCooldown then

        LastFreezeReport = os.clock()

        if IsObstacleAhead() then
            SetStatus(
                "Anti Freeze",
                "No progress, but an obstacle is ahead (likely a wall, not a freeze)",
                true
            )
        elseif StuckTime >= CONFIG.FreezeSustainedDelay then
            SetStatus(
                "Anti Freeze",
                string.format(
                    "Suspected freeze persisting %.1fs, no obstacle found (reported only; Manual Reset is available)",
                    StuckTime
                ),
                true
            )
        else
            SetStatus(
                "Anti Freeze",
                "Suspected freeze: no progress while trying to move, no obstacle found (reported only)",
                true
            )
        end
    end
end

-- =========================================================
-- ANTI FLING
-- Diagnostic only: reports unusually high local velocity.
-- =========================================================

local function CheckFling()
    if not Enabled["Anti Fling"] or not IsCharacterValid() then
        return
    end

    if Humanoid.Sit then
        return
    end

    local velocity = RootPart.AssemblyLinearVelocity
    local speed = velocity.Magnitude

    if speed <= CONFIG.FlingLimit then
        return
    end

    local horizontal = Vector3.new(velocity.X, 0, velocity.Z).Magnitude

    if horizontal <= CONFIG.FlingLimit
        and velocity.Y < 0
        and Humanoid:GetState() == Enum.HumanoidStateType.Freefall then

        return
    end

    SetStatus(
        "Anti Fling",
        string.format(
            "Unusually high velocity detected: %.0f studs/s",
            speed
        ),
        true
    )
end

-- =========================================================
-- ANTI GLITCH
-- Report-only. Does not move or teleport the character.
-- =========================================================

local function CheckGlitch()
    if not Enabled["Anti Glitch"] or not IsCharacterValid() then
        PreviousGlitchPosition = nil
        return
    end

    local current = RootPart.Position
    local previous = PreviousGlitchPosition
    PreviousGlitchPosition = current

    if previous then
        local distance = (current - previous).Magnitude

        if distance > CONFIG.GlitchDistance then
            SetStatus(
                "Anti Glitch",
                string.format(
                    "Large position change detected: %.0f studs (reported only)",
                    distance
                ),
                true
            )
        end
    end
end

-- =========================================================
-- MAIN LOOP
-- =========================================================

Track(RunService.Heartbeat:Connect(function(dt)
    if not Alive then return end

    Accum.Freeze += dt
    Accum.Fling += dt
    Accum.Glitch += dt
    Accum.UI += dt

    if Accum.Freeze >= CONFIG.FreezeCheckInterval then
        local elapsed = Accum.Freeze
        Accum.Freeze = 0
        CheckFreeze(elapsed)
    end

    if Accum.Fling >= CONFIG.FlingCheckInterval then
        Accum.Fling = 0
        CheckFling()
    end

    if Accum.Glitch >= CONFIG.GlitchCheckInterval then
        Accum.Glitch = 0
        CheckGlitch()
    end

    if Accum.UI >= CONFIG.UIRefreshInterval then
        Accum.UI = 0
        RefreshStatus()
    end
end))

RefreshStatus()

print("TR1CKSTERS HUB loaded.")
print("Neon Edition GUI loaded.")
print("Anti Freeze and Anti Glitch are report-only.")
print("Anti Fling reports unusually high local velocity.")
print("Manual Reset is independent of all toggles.")
