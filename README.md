--==================================================
-- PKRI UI LIBRARY
--==================================================
local WindUI = loadstring(game:HttpGet(
"https://raw.githubusercontent.com/Footagesus/WindUI/main/dist/main.lua"
))()

--==================================================
-- WINDOW CONFIG
--==================================================
local Window = WindUI:CreateWindow({
Title = "PKRI HUB V6",
Author = "PKRI DEVELOPMENT",
Icon = "rbxassetid://112554341748897",
Folder = "PKRI_V6_Config",
Size = UDim2.fromOffset(300, 350),
Transparent = true,
Theme = "Dark",
SideBarWidth = 170,
HasOutline = true
})

local sigmaTab = Window:Tab({
Title = "script",
Icon = "scroll-text", -- optional
Locked = false,
})

local Dialog = Window:Dialog({
Icon = "shield-user",
Title = "anti kick",
Content = "script",
Buttons = {
{
Title = "gunakan",
Callback = function()loadstring(game:HttpGet("https://raw.githubusercontent.com/raavenkkj/anti-kick/main/anti-kick.lua"))()
getgenv().AntiKick = true -- Optional
getgenv().Notifications = true -- Optional

print("gunain!")
end,
},
{
Title = "malas cik",
Callback = function()
print("Cancel script tai!")
end,
},
},

})

Window:Tag({
Title = "v6😈",
Icon = "github",
Color = Color3.fromHex("#FFFFFF"),
Radius = 0, -- from 0 to 13
})

local Button = sigmaTab:Button({
Title = "pkri v1",
Desc = "pkri v1 dari rei",
Locked = false,
Callback = function()loadstring(game:HttpGet("https://pastefy.app/JfNiCgLD/raw"))()
-- ...
end
})

local Button = sigmaTab:Button({
Title = "fly v3",
Desc = "fly sepuas nya",
Locked = false,
Callback = function()loadstring(game:HttpGet("https://raw.githubusercontent.com/XNEOFF/FlyGuiV3/main/FlyGuiV3.txt"))()
-- ...
end
})

local Button = sigmaTab:Button({
Title = "alrek sky destroy",
Desc = "hancurkan sky😎",
Locked = false,
Callback = function()loadstring(game:HttpGet("https://raw.githubusercontent.com/AlrecTofficial67/ItsAlrecT67/refs/heads/main/Sky%20destroyerV2_update_ambatukam", true))()
-- ...
end
})

local Button = sigmaTab:Button({
Title = "Laser x ban player",
Desc = "Buat rusuh🤬",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://raw.githubusercontent.com/AlrecTofficial67/FinzuFile_xploTer/refs/heads/main/Laser_H4M4SALON_TEAMPHScommunity.txt",
true
))()
end
})

local Button = sigmaTab:Button({
Title = "Alrect KING FLING",
Desc = "Buat sky destroy",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://raw.githubusercontent.com/alifSTARZ/Alrect_KING_Script_officialGG/refs/heads/main/ByAlrect_GGV5FLING.lua.txt",
true
))()
end
})

local Button = sigmaTab:Button({
Title = "System Broken",
Desc = "Buat fling orang cyuk",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://raw.githubusercontent.com/H20CalibreYT/SystemBroken/main/script",
true
))()
end
})

local Button = sigmaTab:Button({
Title = "kill all sword",
Desc = "buat rusuh",
Locked = false,
Callback = function()loadstring(game:HttpGet("https://raw.githubusercontent.com/Rawbr10/test/refs/heads/main/Kill%20All%20Script%20Universal"))()

-- ...
end

})
local Button = sigmaTab:Button({
Title = "SXTHR HITAM KAN SALON",
Desc = "Script rusuh / hitamkan salon",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://raw.githubusercontent.com/KNTLX69/SXTHR666/refs/heads/main/SIEXTHER-HYTAMKAN",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "Sander XY (Brookhaven)",
Desc = "Brookhaven RP Script",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Brookhaven-RP-Sander-XY-35845",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "BRUTON HUB",
Desc = "Brookhaven RP Hub (New Update)",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Brookhaven-RP-BRUTON-HUB-New-update-78250",
true
))()
end
})

local Button = sigmaTab:Button({
Title = "Lyra Hub (Brookhaven)",
Desc = "Brookhaven RP Script",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Brookhaven-RP-Lyra-hub-OFICIAL-54335",
true
))()
end
})

local Button = sigmaTab:Button({
Title = "Bring Parts V1",
Desc = "Tarik semua part ke player",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Universal-Script-Bring-Parts-V1-69618",
true
))()
end
})

local Button = sigmaTab:Button({
Title = "PKPMRI Special Script",
Desc = "BY PKPMRI",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://pastefy.app/G28yCxEr/raw",
true
))()
end
})

local Button = sigmaTab:Button({
Title = "SP HUB (Brookhaven)",
Desc = "Brookhaven RP Script",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://raw.githubusercontent.com/as6cd0/SP_Hub/refs/heads/main/Brookhaven",
true
))()
end
})

local Button = sigmaTab:Button({
Title = "AeroSecu Brookhaven",
Desc = "Brookhaven RP Script (Aero Univ)",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://raw.githubusercontent.com/Viunze/aerouniv-brookhaven-/refs/heads/main/aerosecu%25brookhaven.lua",
true
))()
end
})

local Button = sigmaTab:Button({
Title = "OpenSource Brookhaven",
Desc = "Brookhaven RP Script (OpenSource)",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://raw.githubusercontent.com/OpenSourceEngine/Script/refs/heads/main/Brookhaven.lua",
true
))()
end
})

local Button = sigmaTab:Button({
Title = "PPRD GUI V5.1",
Desc = "by PPRD GROUP",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://raw.githubusercontent.com/faizarayyangibran-pprd/PPRDGUI_v5.1.lua/main/PPRDGUI_V5.1.lua",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "PRRI V12 Indonesia",
Desc = "PRRI V12 Update by AlrecT",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://raw.githubusercontent.com/AlrecTofficial67/ItsAlrecT67/refs/heads/main/PRRI_V12_UPDATE_INDONESIA_BYalrecT.txt",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "Pastebin Script",
Desc = "invisible script✌️",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://pastebin.com/raw/3Rnd9rHf",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "Lock Player V5",
Desc = "Brookhaven RP | Lock Player",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Brookhaven-RP-LockPlayerV5-78707",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "VR7 Script",
Desc = "Universal Script | VR7",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Universal-Script-VR7-45290",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "Speed Wave (Brookhaven)",
Desc = "Speed Wave English",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Brookhaven-RP-SPEED-WAVE-English-28849",
true
))()
end
})

local Button = sigmaTab:Button({
Title = "PPRAI Script",
Desc = "By Pprai Group",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://pastefy.app/Wcedgb9X/raw",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "Hexagon Hub (Brookhaven)",
Desc = "Brookhaven RP | Hexagon Hub Official",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Brookhaven-RP-Hexagon-Hub-OFFICIAL-60494",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "Chaos Hub",
Desc = "Universal Hub | Chaos Hub",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://raw.githubusercontent.com/Venom-devX/ChaosHub/main/loader.lua",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "Portal script",
Desc = "BY sibahch",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://pastefy.app/b6LOIMqL/raw",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "Fossless Hub V2",
Desc = "Brookhaven RP Script (Fossless)",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Brookhaven-RP-fossless-hub-v2-79692",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "Mickey Panel V2",
Desc = "Brookhaven RP Script (Mickey)",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Brookhaven-RP-MICKEY-PANEL-v2-79714",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "UIDK Panel",
Desc = "Universal Panel Script",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://raw.githubusercontent.com/kigredns/testUIDK/refs/heads/main/panel.lua",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "Free cam",
Desc = "buat mantau wok😂",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://pastebin.com/raw/vbGXyw80",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "Techwear Hub",
Desc = "Brookhaven RP - Techwear Hub",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Brookhaven-RP-Techwear-Hub-79353",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "GumBall Hub V2",
Desc = "Brookhaven RP - GumBall Hub V2",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Brookhaven-RP-GumBall-Hub-V2-40312",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "Pilot Hub",
Desc = "Brookhaven RP - Pilot Hub",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Brookhaven-RP-Pilot-Hub-76592",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "Clude Hub (Brookhaven)",
Desc = "Brookhaven RP Script - Clude Hub",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Brookhaven-RP-CludeHub-43440",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "Crypto Module",
Desc = "Brookhaven RP Crypto Module",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Brookhaven-RP-Crypto-module-79979",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "TEAM FEK Hub",
Desc = "Brookhaven RP - TEAM FEK Script",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Brookhaven-RP-BrookHaven-TEAM-FEK-53285",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "LOL GUI V1",
Desc = "Brookhaven RP - LOL GUI v1",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Brookhaven-RP-LOL-gui-v1-80287",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "FURIA HUB",
Desc = "Brookhaven RP Script (FURIA)",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Brookhaven-RP-FURIA-HUB-47441",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "Neonix Hub",
Desc = "Brookhaven RP - Neonix Script",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Brookhaven-RP-Neonix-brookhaven-script-79687",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "Crypto Module",
Desc = "Brookhaven RP - Crypto Module",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Brookhaven-RP-Crypto-module-79979",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "Roberto Hub",
Desc = "Brookhaven RP Script (Roberto)",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Brookhaven-RP-Roberto-BROKHaven-42077",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "Fake donate",
Desc = "Fake donate wok😹",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://pastefy.app/4iqtSMB6/raw",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "fake chat message",
Desc = "Fake chat(gtw fe kgk)",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://pastefy.app/fsvnQs9V/raw",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "Wendigo",
Desc = "Universal Wendigo Animation",
Locked = false,
Callback = function()
local success, err = pcall(function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Universal-Script-Wendigo-Animation-75269",
true
))()
end)

if not success then
warn("Wendigo Script gagal load:", err)
end
end

})
local Button = sigmaTab:Button({
Title = "fake chat message",
Desc = "Fake chat(gtw fe kgk)",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Universal-Script-Fake-Chat-Message-31131",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "KILLBOOM TxT V3",
Desc = "KillBoom Fix Freemium Indo",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://raw.githubusercontent.com/AlrecTofficial67/ItsAlrecT67/refs/heads/main/K1LLB0OM_TxTV3_Fix_Freemium_indo",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "bypass chat",
Desc = "buat bypass chat ya wok😹",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://raw.githubusercontent.com/G4mg1/fight/refs/heads/main/README.md",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "Lexx Hub",
Desc = "By lexx_txt | key:HUNTER",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://pastebin.com/raw/wAJsuHgf",
true
))()
end
})
local Button = sigmaTab:Button({
Title = "fling",
Desc = "buat fling orang😹",
Callback = function()
loadstring(game:HttpGet("https://pastefy.app/L3zwYSvL/raw"))()
end
})
local Button = sigmaTab:Button({
Title = "XOR Obfuscator GUI",
Desc = "Obfuscator Script (XOR)",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://raw.githubusercontent.com/GhostPlayer352/Test4/refs/heads/main/XOR%20Obfuscator%20Gui",
true
))()
end
})
local Toggle = sigmaTab:Toggle({
Title = "anti afk",
Desc = "Toggle",
Icon = "shield-check",
Type = "Checkbox",
Value = false, -- default value
Callback = function(state)loadstring(game:HttpGet("https://raw.githubusercontent.com/evxncodes/mainroblox/main/anti-afk", true))()
print("Toggle Activated" .. tostring(state))
end
})

local feTab = Window:Tab({
Title = "FE GENESIS SCRIPT",
Icon = "badge-check", -- optional
Locked = false,
})

local Button = feTab:Button({
Title = "Sin dragon",
Desc = "butuh aksesoris!",
Locked = false,
Callback = function()loadstring(game:HttpGet("https://raw.githubusercontent.com/GenesisFE/Genesis/main/Obfuscations/Sin%20Dragon"))()
-- ...
end
})

local Button = feTab:Button({
Title = "Lightning Cannon",
Desc = "butuh aksesoris!",
Locked = false,
Callback = function()loadstring(game:HttpGet("https://raw.githubusercontent.com/GenesisFE/Genesis/main/Obfuscations/Lightning%20Cannon"))()
-- ...
end
})

local Button = feTab:Button({
Title = "Motorcycle",
Desc = "butuh aksesoris!",
Locked = false,
Callback = function()loadstring(game:HttpGet("https://raw.githubusercontent.com/GenesisFE/Genesis/main/Obfuscations/Motorcycle"))()

-- ...
end

})
local Button = feTab:Button({
Title = "Sonic",
Desc = "Sonic kw😹",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Universal-Script-Fe-Sonic-Advanced-script-R15-75664",
true
))()
end
})
local Button = feTab:Button({
Title = "Knucle",
Desc = "Knucle kw😹",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Universal-Script-New-Fe-Knuckles-script-Animations-73249",
true
))()
end
})
local Button = feTab:Button({
Title = "Sonic exe",
Desc = "Sonic exe kw😹",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://pastefy.app/XCtZsGhP/raw",
true
))()
end
})
local Button = feTab:Button({
Title = "Ishowspeed(flash)",
Desc = "El kecepatan wak😹",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://raw.githubusercontent.com/XQZ-official/XQZscripts/refs/heads/main/WallyWest.txt",
true
))()
end
})
local Button = feTab:Button({
Title = "Tails",
Desc = "fe script wak😹",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://rawscripts.net/raw/Universal-Script-Fe-tails-script-animations-73227",
true
))()
end
})
local Button = feTab:Button({
Title = "Zombie",
Desc = "Zombie",
Locked = false,
Callback = function()loadstring(game:HttpGet("https://pastefy.app/JOWniO6o/raw"))()
-- ...
end
})
local Button = feTab:Button({
Title = "fe script",
Desc = "fe script wok 😹",
Locked = false,
Callback = function()
local success, err = pcall(function()
loadstring(game:HttpGet(
"https://pastefy.app/YsJgITXR/raw",
true
))()
end)

if not success then
warn("Script gagal load:", err)
end
end

})
local Button = feTab:Button({
Title = "Fe",
Desc = "Fe script",
Locked = false,
Callback = function()
loadstring(game:HttpGet(
"https://pastebin.com/raw/wNDtRfqR",
true
))()
end
})
local Button = feTab:Button({
Title = "fe script✌️🥷",
Desc = "FE fling animation",
Locked = false,
Callback = function()
pcall(function()
loadstring(game:HttpGet(
"https://raw.githubusercontent.com/alifSTARZ/4LRECT_Universal_fling/refs/heads/main/animation_add_fling_fromindo_Kontol_Alr3CT.txt",
true
))()
end)
end
})
local Button = feTab:Button({
Title = "MAAF KALO BELUM LENGKAP🙏",
Desc = "SEMENTARA 12 DULU",
Locked = false,
Callback = function()
-- ...
end
})

Window:Tag({
Title = "PKRI V6 | UI",
Icon = "thumbs-up",
Color = Color3.fromHex("#606060"),
Radius = 0, -- from 0 to 13
})

WindUI:Notify({
Title = "PKRI V6 UI",
Content = "PKRI V6 BERHASIL DI LOAD",
Duration = 3, -- 3 seconds
Icon = "laugh",
})

local dropdownTab = Window:Tab({
Title = "dropdown",
Icon = "pencil", -- optional
Locked = false,
})

local Dropdown = dropdownTab:Dropdown({
Title = "Dropdown (Multi)",
Desc = "Dropdown Description",
Values = { "Category A", "Category B", "Category C" },
Value = { "Category A" },
Multi = true,
AllowNone = true,
Callback = function(option)
-- option is a table: { "Category A", "Category B" }
print("Categories selected: " .. game:GetService("HttpService"):JSONEncode(option))
end
})

local HubTab = Window:Tab({
Title = "Map Script",
Icon = "map", -- optional
Locked = false,
})
local Button = HubTab:Button({
Title = "shawarma script by alrek",
Desc = "shawarma kiosk",
Locked = false,
Callback = function()loadstring(game:HttpGet("https://raw.githubusercontent.com/AlrecTofficial67/ItsAlrecT67/refs/heads/main/Map_ShawarmaKioskAnomaly", true))()
-- ...
end
})
local Button = HubTab:Button({
Title = "Trash hub",
Desc = "Fish it",
Locked = false,
Callback = function()loadstring(game:HttpGet("https://trashloader.pages.dev/update.lua"))()
-- ...
end
})
local Button = HubTab:Button({
Title = "Lynxx",
Desc = "Fish it",
Locked = false,
Callback = function()loadstring(game:HttpGet("https://raw.githubusercontent.com/4LynxX/Lynx/refs/heads/main/LynxxMain.lua"))()
-- ...
end
})
local Button = HubTab:Button({
Title = "Cartola Hub",
Desc = "brookhaven🏡",
Locked = false,
Callback = function()loadstring(game:HttpGet("https://raw.githubusercontent.com/Davi999z/Cartola-Hub/refs/heads/main/Brookhaven",true))()
-- ...
end
})

local Button = HubTab:Button({
Title = "Coquette Hub",
Desc = "brookhaven🏡",
Locked = false,
Callback = function()loadstring(game:HttpGet("https://raw.githubusercontent.com/Daivd977/Coquettekk/refs/heads/main/README.md"))()
-- ...
end
})

local Button = HubTab:Button({
Title = "Redz Hub",
Desc = "Blox fruit",
Locked = false,
Callback = function()loadstring(game:HttpGet("https://raw.githubusercontent.com/REDzHUB/BloxFruits/main/redz9999"))()
-- ...
end
})

local Button = HubTab:Button({
Title = "Coconut Hub",
Desc = "Blox Fruit",
Locked = false,
Callback = function()loadstring(game:HttpGet("https://raw.githubusercontent.com/123coconut123/BloxFruits/main/Script"))()
-- ...
end
})

local Button = HubTab:Button({
Title = "VoidWare",
Desc = "99 Night",
Locked = false,
Callback = function()loadstring(game:HttpGet("https://raw.githubusercontent.com/VapeVoidware/VW-Add/main/nightsintheforest.lua", true))()
-- ...
end
})

local Button = HubTab:Button({
Title = "H4X",
Desc = "99 Night",
Locked = false,
Callback = function()loadstring(game:HttpGet("https://raw.githubusercontent.com/H4xScripts/Loader/refs/heads/main/loader.lua", true))()
-- ...
end
})

Window:Tag({
Title = "VIP ",
Icon = "circle-dollar-sign",
Color = Color3.fromHex("#FF0000"),
Radius = 0, -- from 0 to 13
})

local ambaTab = Window:Tab({
Title = "color picker",
Icon = "paint-bucket", -- optional
Locked = false,
})

local Colorpicker = ambaTab:Colorpicker({
Title = "Colorpicker",
Desc = "buat gabut",
Default = Color3.fromRGB(0, 255, 0),
Transparency = 0,
Locked = false,
Callback = function(color)
print("Background color: " .. tostring(color))
end
})

local ultrasTab = Window:Tab({
Title = "SLIDER SPEED AND JUMP DLL",
Icon = "settings-2",
Locked = false,
})

-- WALKSPEED
ultrasTab:Slider({
Title = "WalkSpeed",
Desc = "black flash",
Step = 1,
Value = {
Min = 16,
Max = 2000,
Default = 16,
},
Callback = function(value)
local player = game.Players.LocalPlayer
local char = player.Character or player.CharacterAdded:Wait()
local hum = char:FindFirstChildOfClass("Humanoid")
if hum then
hum.WalkSpeed = value
end
end
})

-- JUMPPOWER
ultrasTab:Slider({
Title = "JumpPower",
Desc = "ke surga",
Step = 1,
Value = {
Min = 40,
Max = 3000,
Default = 40,
},
Callback = function(value)
local player = game.Players.LocalPlayer
local char = player.Character or player.CharacterAdded:Wait()
local hum = char:FindFirstChildOfClass("Humanoid")
if hum then
hum.JumpPower = value
end
end
})
ultrasTab:Slider({
Title = "Camera FOV",
Desc = "luasin pandangan",
Step = 1,
Value = {
Min = 60,
Max = 120,
Default = 70,
},
Callback = function(value)
local camera = workspace.CurrentCamera
if camera then
camera.FieldOfView = value
end
end
})
ultrasTab:Slider({
Title = "Gravity",
Desc = "atur gravitasi dunia",
Step = 1,
Value = {
Min = 0,
Max = 500,
Default = workspace.Gravity
},
Callback = function(value)
workspace.Gravity = value
end
})# Pkri-V6-project
