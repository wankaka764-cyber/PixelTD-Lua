local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local GuiService = game:GetService("GuiService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local HttpService = game:GetService("HttpService")

local LocalPlayer = Players.LocalPlayer
local PlayerScripts = LocalPlayer:WaitForChild("PlayerScripts")
local PixelTDClient = PlayerScripts:WaitForChild("PixelTDClient")
local ClientState = require(PixelTDClient:WaitForChild("ClientState"))
local TowerVisuals = require(PixelTDClient:WaitForChild("TowerVisuals"))
local G = ClientState.G

local UI_NAME = "ProjectPixelTD_DDDD"
local CONFIG_FILE = "ProjectPixelTD_Voltz_Config.json"

local parentGui = LocalPlayer:WaitForChild("PlayerGui")
if parentGui:FindFirstChild(UI_NAME) then
    parentGui[UI_NAME]:Destroy()
end

local State = {
    CurrentTab = "MAIN",
    AutoPlace = false,
    AutoUpgrade = false,
    AutoRetry = false,
    AutoAbility = false,
    AutoTraitBelt = false,
    AutoClaimQuests = false,
    AutoConveyor = false,
    AutoRollTrait = false,
    AutoSummon = false,
    FarmFirst = true,
    TargetPriority = "off", -- "off" | "first" | "last" | "strong"
    SummonOnlyHigh = true,
    SummonAmount = 10,
    Mode = "Spawn",
    EnabledSlots = { [1] = true, [2] = false, [3] = false, [4] = false, [5] = false, [6] = false },
    SelectedRaid = 1,
    SelectedDungeon = 1,
    RaidAct = 1,
    DungeonAct = 1,
    RaidDiff = "easy",
    DungeonDiff = "easy",
    SelectedUnitKey = nil,
    TargetTraitIdx = 1,
    TargetTraitId = nil,
    PlaceDelay = 0.25,
    UpgradeDelay = 0.4,
    RetryDelay = 1.5,
    AbilityDelay = 0.5,
    BeltDelay = 0.4,
    ConveyorDelay = 0.35,
    QuestDelay = 2.0,
    TraitDelay = 0.35,
    SummonDelay = 0.6,
    Minimized = false,
    SideVisible = true,
    LeftVisible = true,
}

-- ========================
-- Save / Load Config
-- ========================
local function saveConfig()
    if typeof(writefile) ~= "function" then return end
    local slotsArr = {}
    for i = 1, 6 do
        slotsArr[i] = State.EnabledSlots[i] == true
    end
    local payload = {
        AutoPlace = State.AutoPlace,
        AutoUpgrade = State.AutoUpgrade,
        AutoRetry = State.AutoRetry,
        AutoAbility = State.AutoAbility,
        AutoTraitBelt = State.AutoTraitBelt,
        AutoClaimQuests = State.AutoClaimQuests,
        AutoConveyor = State.AutoConveyor,
        FarmFirst = State.FarmFirst,
        TargetPriority = State.TargetPriority,
        SummonOnlyHigh = State.SummonOnlyHigh,
        SummonAmount = State.SummonAmount,
        Mode = State.Mode,
        EnabledSlots = slotsArr,
        SelectedRaid = State.SelectedRaid,
        SelectedDungeon = State.SelectedDungeon,
        RaidAct = State.RaidAct,
        DungeonAct = State.DungeonAct,
        RaidDiff = State.RaidDiff,
        DungeonDiff = State.DungeonDiff,
        TargetTraitId = State.TargetTraitId,
        SideVisible = State.SideVisible,
        LeftVisible = State.LeftVisible,
    }
    pcall(function()
        writefile(CONFIG_FILE, HttpService:JSONEncode(payload))
    end)
end

local function loadConfig()
    if typeof(isfile) ~= "function" or typeof(readfile) ~= "function" then return end
    local okExists, exists = pcall(isfile, CONFIG_FILE)
    if not okExists or not exists then return end

    local okRead, raw = pcall(readfile, CONFIG_FILE)
    if not okRead or type(raw) ~= "string" or raw == "" then return end

    local okDec, data = pcall(function()
        return HttpService:JSONDecode(raw)
    end)
    if not okDec or type(data) ~= "table" then return end

    local boolKeys = {
        "AutoPlace", "AutoUpgrade", "AutoRetry", "AutoAbility",
        "AutoTraitBelt", "AutoClaimQuests", "AutoConveyor", "FarmFirst", "SummonOnlyHigh", "SideVisible", "LeftVisible"
    }
    for _, k in ipairs(boolKeys) do
        if type(data[k]) == "boolean" then
            State[k] = data[k]
        end
    end
    if type(data.Mode) == "string" then State.Mode = data.Mode end
    if type(data.TargetPriority) == "string" then State.TargetPriority = data.TargetPriority end
    if type(data.SummonAmount) == "number" then State.SummonAmount = data.SummonAmount end
    if type(data.SelectedRaid) == "number" then State.SelectedRaid = data.SelectedRaid end
    if type(data.SelectedDungeon) == "number" then State.SelectedDungeon = data.SelectedDungeon end
    if type(data.RaidAct) == "number" then State.RaidAct = data.RaidAct end
    if type(data.DungeonAct) == "number" then State.DungeonAct = data.DungeonAct end
    if type(data.RaidDiff) == "string" then State.RaidDiff = data.RaidDiff end
    if type(data.DungeonDiff) == "string" then State.DungeonDiff = data.DungeonDiff end
    if type(data.TargetTraitId) == "string" then State.TargetTraitId = data.TargetTraitId end

    if type(data.EnabledSlots) == "table" then
        for i = 1, 6 do
            local v = data.EnabledSlots[i]
            if v == nil then v = data.EnabledSlots[tostring(i)] end
            if type(v) == "boolean" then
                State.EnabledSlots[i] = v
            end
        end
    end
end

loadConfig()

local RARITY_RANK = {
    COMMON = 1,
    RARE = 1,
    EPIC = 2,
    LEGENDARY = 3,
    MYTHIC = 4,
    EXCLUSIVE = 5,
    SECRET = 6,
    GODLIKE = 7,
}

local MainStatusLbl
local function setMainStatus(msg)
    if MainStatusLbl then
        MainStatusLbl.Text = tostring(msg)
    end
end

-- ========================
-- Game Logic Helpers
-- ========================
local function isPlaying()
    return G and G.state == "playing" and not G.tutorial
end

local function getSlotInfo(slotIndex)
    local slot = ClientState.slots and ClientState.slots[slotIndex]
    if slot and slot.id and slot.def then
        return slot.id, slot.def
    end
    local fallbackId = G.loadout and G.loadout[slotIndex]
    if fallbackId and ClientState.Towers and ClientState.Towers[fallbackId] then
        return fallbackId, ClientState.Towers[fallbackId].stats
    end
    return nil, nil
end

local function countPlacedOf(towerId)
    local count = 0
    for _, v in ipairs(G.towers or {}) do
        if v.id == towerId and not v.minion and not v.remote then
            count = count + 1
        end
    end
    return count
end

local function getMaxPlacedOf(towerId, stats)
    return (ClientState.maxPlacedFor and ClientState.maxPlacedFor(towerId)) or stats.maxPlaced
end

local function isFarmUnit(stats)
    return stats and (stats.waveIncome ~= nil and stats.waveIncome ~= false)
end

local function areAllEnabledUnitsPlaced()
    local hasAnySlot = false
    for i = 1, 6 do
        if State.EnabledSlots[i] then
            local towerId, stats = getSlotInfo(i)
            if towerId and stats then
                hasAnySlot = true
                local maxPlaced = getMaxPlacedOf(towerId, stats)
                local placed = countPlacedOf(towerId)
                if maxPlaced then
                    if placed < maxPlaced then
                        return false
                    end
                elseif placed < 1 then
                    return false
                end
            end
        end
    end
    return hasAnySlot
end

local function canAffordAndNotMaxed(towerId, stats)
    local conveyorRun = ClientState.conveyorRun and ClientState.conveyorRun()
    if not conveyorRun and (G.money or 0) < (stats.cost or 0) then
        return false, "money"
    end

    local maxPlaced = getMaxPlacedOf(towerId, stats)
    if maxPlaced and not conveyorRun then
        if countPlacedOf(towerId) >= maxPlaced then
            return false, "max"
        end
    end

    return true, nil
end

local function isValidSpotFor(stats, x, y)
    if not ClientState.canPlace then
        return false
    end
    local ok, can = pcall(ClientState.canPlace, x, y)
    if not ok or not can then
        return false
    end
    if stats and stats.requiresHill and ClientState.isOnHill then
        local okH, onHill = pcall(ClientState.isOnHill, x, y)
        if not okH or not onHill then
            return false
        end
    end
    return true
end

local function getEnemySpawnXY()
    local VW = ClientState.VW or 480
    local VH = ClientState.VH or 270
    if type(ClientState.pathPos) == "function" then
        local ok, a, b = pcall(ClientState.pathPos, 10)
        if ok and a then
            if type(a) == "number" and type(b) == "number" then
                return a, b
            elseif typeof(a) == "Vector2" then
                return a.X, a.Y
            elseif type(a) == "table" then
                local px = a.X or a.x or a[1]
                local py = a.Y or a.y or a[2]
                if px and py then return px, py end
            end
        end
    end
    if G and type(G.enemies) == "table" and G.enemies[1] then
        local e = G.enemies[1]
        local ex = e.x or (e.pos and e.pos.X)
        local ey = e.y or (e.pos and e.pos.Y)
        if ex and ey then return ex, ey end
    end
    return VW * 0.25, VH * 0.5
end

local function findNearSpawnSpot(stats)
    local sx, sy = getEnemySpawnXY()
    if not sx or not sy then
        return nil, nil
    end

    local VW = ClientState.VW or 480
    for radius = 16, 240, 10 do
        local steps = math.max(12, math.floor(radius * 0.5))
        for i = 0, steps - 1 do
            local angle = (i / steps) * math.pi * 2
            local x = math.clamp(math.floor(sx + math.cos(angle) * radius + 0.5), 12, VW - 12)
            local y = math.clamp(math.floor(sy + math.sin(angle) * radius + 0.5), 36, 216)
            if isValidSpotFor(stats, x, y) then
                return x, y
            end
        end
    end
    return nil, nil
end

local function findGridSpot(stats)
    local VW = ClientState.VW or 480
    for y = 36, 216, 8 do
        for x = 12, VW - 12, 8 do
            if isValidSpotFor(stats, x, y) then
                return x, y
            end
        end
    end
    return nil, nil
end

local function getCanvasMouseXY()
    local canvas = ClientState.canvas or ClientState.hudLayer
    if not canvas then return nil, nil end

    local absPos = canvas.AbsolutePosition
    local absSize = canvas.AbsoluteSize
    if absSize.X <= 0 or absSize.Y <= 0 then return nil, nil end

    local mouseLoc = UserInputService:GetMouseLocation()
    local screenGui = canvas:FindFirstAncestorOfClass("ScreenGui")
    local mx, my = mouseLoc.X, mouseLoc.Y

    if not screenGui or not screenGui.IgnoreGuiInset then
        local inset = GuiService:GetGuiInset()
        mx = mx - inset.X
        my = my - inset.Y
    end

    local VW = ClientState.VW or 480
    local VH = ClientState.VH or 270
    local x = math.clamp(math.floor(((mx - absPos.X) / absSize.X) * VW + 0.5), 12, VW - 12)
    local y = math.clamp(math.floor(((my - absPos.Y) / absSize.Y) * VH + 0.5), 36, 216)

    return x, y
end

local function placeUnitAuto(slotIndex)
    if not isPlaying() then return false end
    if not ClientState.startPlacing or not ClientState.tryPlace then
        setMainStatus("ERR: MISSING startPlacing/tryPlace")
        return false
    end

    local towerId, stats = getSlotInfo(slotIndex)
    if not towerId or not stats then
        setMainStatus("SLOT " .. tostring(slotIndex) .. " EMPTY")
        return false
    end

    local canAfford, reason = canAffordAndNotMaxed(towerId, stats)
    if not canAfford then
        if reason == "money" then
            setMainStatus("NEED $" .. tostring(stats.cost or 0) .. " (" .. tostring(towerId) .. ")")
        end
        return false
    end

    local x, y
    if State.Mode == "Mouse" then
        local mx, my = getCanvasMouseXY()
        if mx and my and isValidSpotFor(stats, mx, my) then
            x, y = mx, my
        end
    elseif State.Mode == "Scan" then
        x, y = findGridSpot(stats)
    else
        x, y = findNearSpawnSpot(stats)
        if not x or not y then
            x, y = findGridSpot(stats)
        end
    end

    if not x or not y then
        setMainStatus("NO VALID SPOT: " .. tostring(towerId))
        return false
    end

    local okStart, errStart = pcall(ClientState.startPlacing, towerId)
    if not okStart then
        setMainStatus("START ERR: " .. tostring(errStart))
        return false
    end
    if G.placing ~= towerId then
        setMainStatus("BLOCKED startPlacing (" .. tostring(G.placing) .. ")")
        return false
    end

    local beforeCount = type(G.towers) == "table" and #G.towers or 0
    local okTry, errTry = pcall(ClientState.tryPlace, x, y)
    if not okTry then
        if ClientState.cancelPlacing then pcall(ClientState.cancelPlacing) end
        setMainStatus("PLACE ERR: " .. tostring(errTry))
        return false
    end

    local afterCount = type(G.towers) == "table" and #G.towers or 0
    if afterCount > beforeCount or G.placing == nil then
        setMainStatus(string.format("PLACED %s (%d,%d)", tostring(towerId), x, y))
        return true
    else
        if ClientState.cancelPlacing then pcall(ClientState.cancelPlacing) end
        setMainStatus(string.format("TRYPLACE BLOCKED (%d,%d)", x, y))
        return false
    end
end

local function hasUnmaxedFarmSlot()
    for i = 1, 6 do
        if State.EnabledSlots[i] then
            local towerId, stats = getSlotInfo(i)
            if towerId and stats and isFarmUnit(stats) then
                local maxPlaced = getMaxPlacedOf(towerId, stats) or 1
                if countPlacedOf(towerId) < maxPlaced then
                    return i, towerId, stats
                end
            end
        end
    end
    return nil, nil, nil
end

local function isGuiVisible(obj)
    local cur = obj
    while cur do
        if cur:IsA("GuiObject") and not cur.Visible then
            return false
        elseif cur:IsA("ScreenGui") and not cur.Enabled then
            return false
        end
        cur = cur.Parent
    end
    return true
end

local function tryAutoRetry()
    if not G or G.state == "playing" or G.state == "menu" then
        return false
    end

    for _, fnName in ipairs({ "retry", "retryMatch", "playAgain", "restart" }) do
        if type(ClientState[fnName]) == "function" then
            local ok = pcall(ClientState[fnName])
            if ok then return true end
        end
    end

    local roots = {}
    if ClientState.hudLayer then table.insert(roots, ClientState.hudLayer) end
    local pg = LocalPlayer:FindFirstChild("PlayerGui")
    if pg then table.insert(roots, pg) end

    for _, root in ipairs(roots) do
        for _, inst in ipairs(root:GetDescendants()) do
            if inst:IsA("TextButton") and isGuiVisible(inst) then
                local txt = string.upper(inst.Text or "")
                local name = string.upper(inst.Name or "")
                if txt:find("RETRY") or txt:find("PLAY AGAIN") or txt:find("AGAIN")
                    or name:find("RETRY") or name:find("PLAYAGAIN") then
                    if typeof(firesignal) == "function" then
                        pcall(firesignal, inst.Activated)
                        pcall(firesignal, inst.MouseButton1Click)
                        return true
                    end
                end
            end
        end
    end

    return false
end

local function getActiveSlots()
    local list = {}
    for i = 1, 6 do
        if State.EnabledSlots[i] then
            table.insert(list, i)
        end
    end
    return list
end

local function resolveStageTarget(mapObj, diffChoice)
    if diffChoice == "insane" and mapObj.insane then
        return {
            id = mapObj.insane,
            name = mapObj.name,
            acts = mapObj.acts,
            insaneOf = mapObj,
        }, "hard"
    end
    return mapObj, diffChoice
end

local function enterStageDirect(modeKey, mapObj, act, diffChoice)
    if not ClientState.openLobby then
        return false, "OPEN LOBBY NOT READY"
    end

    local targetMap, realDiff = resolveStageTarget(mapObj, diffChoice)
    ClientState.selectedMode = modeKey
    ClientState.selectedMap = targetMap
    ClientState.selectedAct = math.clamp(act, 1, targetMap.acts or 1)
    ClientState.selectedDifficulty = realDiff
    ClientState.selectedVariant = nil

    pcall(ClientState.openLobby)

    task.delay(0.3, function()
        local remotesFolder = ReplicatedStorage:FindFirstChild("PixelTDRemotes")
        local launchRemote = remotesFolder and remotesFolder:FindFirstChild("PartyLaunch")
        if launchRemote then
            pcall(function() launchRemote:FireServer() end)
        end
    end)

    return true, "ENTERING " .. tostring(mapObj.name)
end

local function calcEntryDps(unitId, entry, traits)
    local stats = entry and entry.stats
    if not stats or stats.noAttack or stats.waveIncome then
        return 0
    end
    local dmg = tonumber(stats.damage) or 0
    local cd = tonumber(stats.cooldown) or 1
    local traitMods = nil
    if traits and #traits > 0 and ClientState.Traits and ClientState.Traits.combine then
        local okT, resT = pcall(ClientState.Traits.combine, traits, stats)
        if okT then traitMods = resT end
    end

    if traitMods then
        dmg = dmg * (traitMods.dmg or 1)
        cd = cd * (traitMods.cd or 1)
    end

    local minSpa = (ClientState.Config and ClientState.Config.MinSPA) or 0.5
    local animTime = (entry.look and entry.look.animTime) or 0

    if ClientState.dpsOf then
        local fakeTower = {
            id = unitId,
            def = stats,
            stats = stats,
            look = entry.look,
            damage = dmg,
            cooldown = cd,
            level = 1,
            critChance = math.clamp((stats.critChance or 0) + (traitMods and traitMods.crit or 0), 0, 1),
            critMultiplier = (stats.critMultiplier or 2) + (traitMods and traitMods.critDmg or 0),
            dotMult = traitMods and traitMods.dot or 1,
            dots = stats.dots and table.clone(stats.dots) or stats.dot and { stats.dot } or {},
        }
        local ok, res = pcall(ClientState.dpsOf, fakeTower, dmg, cd, 1, animTime, minSpa)
        if ok and type(res) == "number" and res == res and res < math.huge then
            return res
        end
    end

    return dmg / math.max(minSpa, cd + animTime, 0.1)
end

local function collectOwnedUnits()
    local list = {}
    if type(ClientState.ownedEntries) == "function" then
        local ok, entries = pcall(ClientState.ownedEntries)
        if ok and type(entries) == "table" then
            for _, a in ipairs(entries) do
                local towerEntry = ClientState.Towers and ClientState.Towers[a.id]
                if towerEntry and towerEntry.stats then
                    table.insert(list, {
                        key = a.key,
                        id = a.id,
                        uid = a.uid,
                        eq = a.eq == true,
                        shiny = a.shiny == true,
                        skin = a.skin,
                        traits = a.traits,
                        entry = towerEntry,
                        stats = towerEntry.stats,
                        dps = calcEntryDps(a.id, towerEntry, a.traits),
                    })
                end
            end
        end
    end

    if #list == 0 then
        local seen = {}
        for i = 1, 6 do
            local uId = getSlotInfo(i)
            local towerEntry = uId and ClientState.Towers and ClientState.Towers[uId]
            if uId and towerEntry and not seen[uId] then
                seen[uId] = true
                local tr = ClientState.traitsFor and ClientState.traitsFor(uId)
                table.insert(list, {
                    key = uId,
                    id = uId,
                    uid = ClientState.equippedUid and ClientState.equippedUid(uId) or nil,
                    eq = true,
                    shiny = ClientState.shinyFor and ClientState.shinyFor(uId) == true,
                    skin = ClientState.skinFor and ClientState.skinFor(uId) or nil,
  
