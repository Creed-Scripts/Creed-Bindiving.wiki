## 🔧 Config (config.lua)

```lua
Config = {}

-- General Settings
Config.Debug = false

-- Framework: "QB", "ESX", or "QBOX"
Config.Framework = "QB"

-- Inventory System: "ox", "qb", "qs", or other
Config.Inventory = "ox"

-- Target Configuration
Config.Target = {
    system = "ox_target", -- "ox_target", "qb-target", "qtarget", etc.

    bins = {
        "prop_dumpster_01a",
        "prop_dumpster_02a",
        "prop_dumpster_02b",
        "prop_dumpster_4a",
        "prop_dumpster_4b"
    }
}

-- Search Settings
Config.Search = {
    time = 5000, -- Search duration in ms
    anim = {
        dict = "amb@prop_human_bum_bin@base",
        name = "base"
    },
    progressLabel = "Searching the bin..."
}

-- Cooldown (per bin in seconds)
Config.Cooldown = 300

-- Loot Table (chance = %, amount is min/max)
Config.Loot = {
    { item = "plastic", amount = {1, 3}, chance = 80 },
    { item = "scrap_metal", amount = {1, 2}, chance = 60 },
    { item = "rare_gem", amount = {1, 1}, chance = 10 },
}
