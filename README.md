## Removing Valheim Plus (Client-Side Only)

Use these steps when removing **Valheim Plus** from a Valheim game client without changing dedicated server files. Before starting, back up your local character saves (`.fch`) and `BepInEx\config\org.bepinex.plugins.valheim_plus.cfg` in case you want to reference or restore your settings later.

### 1. Remove Valheim Plus From Your Client PC
1. Close Valheim completely (and exit your mod manager if using one).
2. Open your client `BepInEx\plugins\` folder and delete `ValheimPlus.dll` (and any Valheim Plus plugin subfolder if present).
3. Open your client `BepInEx\` folder and delete the `vplus-data` folder.
4. If using a mod manager such as **r2modman** or **Thunderstore**, disable or uninstall **Valheim Plus** in your client profile so it is not re-added on launch.
5. *(Optional)* Delete `BepInEx\config\org.bepinex.plugins.valheim_plus.cfg` if you do not want the old client config file left behind.

### 2. Reconnect & Check Server Compatibility
1. Launch Valheim and connect to your server.
2. Watch for connection or mod-enforcement errors—if the server enforces Valheim Plus or requires matching mods (`enforceMod` / mod sync), you will need to coordinate with the server admin before joining.
3. Check `BepInEx\LogOutput.log` to confirm **Valheim Plus** no longer loads and no client plugins report missing dependencies or patch errors.

### 3. Verify Client Behavior After Removal
1. Open chests, carts, ships, and crafting stations to confirm interactions work smoothly without client-side freezes or broken transpiler patches.
2. Check your character inventory and any local storage—if items were previously placed in expanded grid spaces, make sure everything you need is easy to reach.
3. Expect client-side Valheim Plus tweaks (such as custom HUD/clock formatting, client-side auto-stack/auto-repair behavior, or expanded personal grid sizing) to revert to vanilla or whatever your remaining client mods provide.

***THESE ARE THE MODs AND VERSION NUMBERS BEING USED ON THE SERVER***
denikson-BepInExPack_Valheim-5.4.2360
GoldenJude-Blacksmiths_tools-3.0.0
GoldenJude-Judes_Equipment-3.0.1
LEGIOmods-MegingjordUpgrades-1.0.2
MeadWorks-Cheats-1.2.7
MeadWorks-Core-1.2.7
MeadWorks-Crafting-1.2.7
MeadWorks-Creatures-1.2.7
MeadWorks-Dungeons-1.2.7
MeadWorks-Equipment-1.2.7
MeadWorks-Farming-1.2.7
MeadWorks-Inventory-1.2.7
MeadWorks-Skills-1.2.7
MeadWorks-Travel-1.2.7
MeadWorks-World-1.2.7
MidnightMods-RecipeManager-0.13.0
romaindurand-OverweightSkill-1.0.5
sighsorry-ServerManager-1.3.2
ValheimModding-Jotunn-2.30.3
ValheimModding-YamlDotNet-16.3.1
yadren1y-PerfectWisp-0.1.10
