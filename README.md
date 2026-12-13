--[[
    xanhbeomo HUB
    Blox Fruits - Delta
    Bunny Blue Edition
]]

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")

local player = Players.LocalPlayer
local gui = Instance.new("ScreenGui")
gui.Name = "xanhbeomoHUB"
gui.ResetOnSpawn = false
gui.Parent = game:GetService("CoreGui")

local main = Instance.new("Frame", gui)
main.Size = UDim2.fromOffset(570, 390)
main.Position = UDim2.new(0.5, -285, 0.5, -195)
main.BackgroundColor3 = Color3.fromRGB(15, 25, 45)
main.Active = true
main.Draggable = true

Instance.new("UICorner", main).CornerRadius =
    UDim.new(0, 14)

local stroke = Instance.new("UIStroke", main)
stroke.Color = Color3.fromRGB(0, 150, 255)
stroke.Thickness = 2

local title = Instance.new("TextLabel", main)
title.Size = UDim2.new(1, 0, 0, 65)
title.BackgroundColor3 = Color3.fromRGB(10, 35, 75)
title.Text = "🐰 xanhbeomo HUB"
title.TextColor3 = Color3.new(1,1,1)
title.TextSize = 25
title.Font = Enum.Font.GothamBold

local sidebar = Instance.new("Frame", main)
sidebar.Position = UDim2.fromOffset(10, 75)
sidebar.Size = UDim2.fromOffset(145, 300)
sidebar.BackgroundTransparency = 1

local content = Instance.new("Frame", main)
content.Position = UDim2.fromOffset(165, 75)
content.Size = UDim2.fromOffset(395, 300)
content.BackgroundColor3 = Color3.fromRGB(22, 35, 58)

Instance.new("UICorner", content).CornerRadius =
    UDim.new(0, 10)

local tabs = {
    "Farm", "Boss", "Raid", "Sea",
    "Fruit", "Player", "Teleport", "Settings"
}

local killAura = false

local function clearContent()
    for _, v in pairs(content:GetChildren()) do
        v:Destroy()
    end
end

local function addButton(name, callback)
    local b = Instance.new("TextButton", content)
    b.Size = UDim2.new(1, -20, 0, 45)
    b.Position = UDim2.fromOffset(10,
        10 + (#content:GetChildren() * 52))
    b.BackgroundColor3 = Color3.fromRGB(35, 65, 105)
    b.TextColor3 = Color3.new(1,1,1)
    b.TextSize = 16
    b.Font = Enum.Font.GothamBold
    b.Text = name
    Instance.new("UICorner", b).CornerRadius =
        UDim.new(0, 8)
    b.MouseButton1Click:Connect(callback)
end

local function showTab(tab)
    clearContent()

    if tab == "Farm" then
        addButton("Kill Aura: OFF", function()
            killAura = not killAura
            -- Shared toggle state only
            -- Combat automation not implemented
        end)

        addButton("Auto Farm Level", function() end)
        addButton("Auto Farm Mastery", function() end)
        addButton("Auto Quest", function() end)

    elseif tab == "Boss" then
        addButton("Auto Boss", function() end)
        addButton("Boss ESP", function() end)

    elseif tab == "Raid" then
        addButton("Auto Raid", function() end)

    elseif tab == "Sea" then
        addButton("Sea Beast", function() end)

    elseif tab == "Fruit" then
        addButton("Fruit ESP", function() end)
        addButton("Fruit Sniper", function() end)

    elseif tab == "Player" then
        addButton("Player ESP", function() end)

    elseif tab == "Teleport" then
        addButton("Island Teleport", function() end)

    elseif tab == "Settings" then
        addButton("Language: Vietnamese", function() end)
    end
end

for i, tab in ipairs(tabs) do
    local b = Instance.new("TextButton", sidebar)
    b.Size = UDim2.new(1, 0, 0, 34)
    b.Position = UDim2.fromOffset(0, (i-1)*37)
    b.BackgroundColor3 = Color3.fromRGB(25, 65, 115)
    b.TextColor3 = Color3.new(1,1,1)
    b.Text = tab
    b.TextSize = 15
    b.Font = Enum.Font.GothamBold

    Instance.new("UICorner", b).CornerRadius =
        UDim.new(0, 7)

    b.MouseButton1Click:Connect(function()
        showTab(tab)
    end)
end

showTab("Farm")

local close = Instance.new("TextButton", main)
close.Size = UDim2.fromOffset(35, 30)
close.Position = UDim2.new(1, -40, 0, 5)
close.Text = "X"
close.TextSize = 18
close.BackgroundColor3 = Color3.fromRGB(180, 40, 50)
close.TextColor3 = Color3.new(1,1,1)

close.MouseButton1Click:Connect(function()
    gui:Destroy()
end)
