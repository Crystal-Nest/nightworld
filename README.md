![Nightworld banner](https://raw.githubusercontent.com/crystal-nest/mod-fancy-assets/main/nightworld/banner.png)

---
![Minecraft](https://raw.githubusercontent.com/crystal-nest/mod-fancy-assets/main/minecraft/minecraft.svg)[![26.4.x](https://raw.githubusercontent.com/crystal-nest/mod-fancy-assets/main/minecraft/26-4-x.svg "26.4.x")](https://modrinth.com/mod/nightworld/versions?g=26.4)![Separator](https://raw.githubusercontent.com/crystal-nest/mod-fancy-assets/main/separator.svg)[![26.3](https://raw.githubusercontent.com/crystal-nest/mod-fancy-assets/main/minecraft/26-3.svg "26.3")](https://modrinth.com/mod/nightworld/versions?g=26.3)![Separator](https://raw.githubusercontent.com/crystal-nest/mod-fancy-assets/main/separator.svg)[![26.1.x](https://raw.githubusercontent.com/crystal-nest/mod-fancy-assets/main/minecraft/26-1-x.svg)](https://modrinth.com/mod/nightworld/versions?g=26.1)

![Loader](https://raw.githubusercontent.com/crystal-nest/mod-fancy-assets/main/loader/loader.svg)[![NeoForge](https://raw.githubusercontent.com/crystal-nest/mod-fancy-assets/main/loader/neoforge.svg)](https://modrinth.com/mod/nightworld/versions?l=neoforge)![Separator](https://raw.githubusercontent.com/crystal-nest/mod-fancy-assets/main/separator.svg)[![Fabric](https://raw.githubusercontent.com/crystal-nest/mod-fancy-assets/main/loader/fabric.svg)](https://modrinth.com/mod/nightworld/versions?l=fabric)

![Overlay](https://raw.githubusercontent.com/crystal-nest/mod-fancy-assets/main/side/server.svg)

![Issues](https://raw.githubusercontent.com/crystal-nest/mod-fancy-assets/main/github/issues.svg)[![GitHub](https://raw.githubusercontent.com/crystal-nest/mod-fancy-assets/main/github/github.svg)](https://github.com/crystal-nest/nightworld/issues)

---

## 📝 **Description**

Explore the Nightworld, a similar world to the Overworld, but it's always night and beds explode!  
It's a perfect choice for both multiplayer servers who need the nighttime but can't coordinate many players and for single players in search of a more challenging Overworld!

[![Minecraft Storage](https://raw.githubusercontent.com/crystal-nest/mod-fancy-assets/main/nightworld/minecraft-storage-banner.png "Minecraft Storage")](https://minecraftstorage.com/mods/nightworld?ref=crystal-nest)

## ✨ **Features**

- Required **only server side**!
- Compatible with both Vanilla and modded clients!
- Can be added to a server/single player world at any time!
- Enter the Nightworld by creating a portal with **crying obsidian**.
- Similarly to Nether portals spawning zombified piglins, Nightworld portals can spawn zombies and skeletons!
- Respawn anchors work just fine!
- You can change the portal frame block to anything you like (yes, even multiple blocks!) with a simple datapack!
- You make so that only specific item(s) are able to light up Nightworld portals with a simple datapack!

## ⚙️ **Configuration**

To create a datapack configuration you have to follow a few simple steps:

1. Create a datapack following [this guide](https://minecraft.wiki/w/Tutorials/Creating_a_data_pack).
2. If you want to tweak the portals frame, define under `nightworld` namespace a block tag called `nightworld_portal_frame.json` that contains:
   ```jsonc
   {
     "replace": true,
     "values": [
       // List of block IDs
     ]
   }
   ```
3. If you want to tweak the portals igniter, define under `nightworld` namespace an item tag called `nightworld_portal_igniter.json` that contains:
   ```jsonc
   {
     "replace": true,
     "values": [
       // List of item IDs
     ]
   }
   ```

That's all!

## 🤝 **Compatibilities**

| Mod                                                            | Loader |                                                         Compatibility                                                          |
|:---------------------------------------------------------------|:------:|:------------------------------------------------------------------------------------------------------------------------------:|
| [Crying Portals](https://modrinth.com/mod/crying-portals)      |  All   |                                                          Incompatible                                                          |
| [Immersive Portals](https://modrinth.com/mod/immersiveportals) |  All   |                                                          Incompatible                                                          |
| [BetterNether](https://modrinth.com/mod/betternether)          | Fabric |                                                           Compatible                                                           |
| [Very Many Players](https://modrinth.com/mod/vmp-fabric)       | Fabric |                                           Compatible with `use_async_portals=false`                                            |
| [Canary](https://modrinth.com/mod/canary)                      | Forge  | Compatible with [fast portals](https://github.com/AbdElAziz333/Canary/wiki/Configuration-File#mixinaipoifast_portals) disabled |

## **Dependencies**

| Mod                                                                   | Loader | Requirement |
|:----------------------------------------------------------------------|:------:|:-----------:|
| [Cobweb](https://modrinth.com/mod/cobweb)                             |  All   |  Required   |
| [Server Sided Portals](https://modrinth.com/mod/server-sided-portals) |  All   |  Required   |

## 📜 **License and right of use**

Feel free to use this mod for any modpack or video, just be sure to give credit and possibly link [here](https://github.com/crystal-nest/nightworld#readme).  
This project is published under the [Crystal Nest Community License v1](https://github.com/crystal-nest/nightworld/blob/master/LICENSE).

## ❤️ **Support the Nest**

<a href="https://crystalnest.it"><img alt="Crystal Nest Website" src="https://raw.githubusercontent.com/crystal-nest/mod-fancy-assets/main/crystal-nest/pic512.png" width="14.286%"></a><a href="https://discord.gg/BP6EdBfAmt"><img alt="Discord" src="https://raw.githubusercontent.com/crystal-nest/mod-fancy-assets/main/discord/discord512.png" width="14.286%"></a><a href="https://www.patreon.com/crystalspider"><img alt="Patreon" src="https://raw.githubusercontent.com/crystal-nest/mod-fancy-assets/main/patreon/patreon512.png" width="14.286%"></a><a href="https://ko-fi.com/crystalspider"><img alt="Ko-fi" src="https://raw.githubusercontent.com/crystal-nest/mod-fancy-assets/main/kofi/kofi512.png" width="14.286%"></a><a href="https://github.com/Crystal-Nest"><img alt="Our other projects" src="https://raw.githubusercontent.com/crystal-nest/mod-fancy-assets/main/github/github512.png" width="14.286%"></a><a href="https://modrinth.com/organization/crystal-nest"><img alt="Modrinth" src="https://raw.githubusercontent.com/crystal-nest/mod-fancy-assets/main/modrinth/modrinth512.png" width="14.286%"></a><a href="https://www.curseforge.com/members/crystalspider/projects"><img alt="CurseForge" src="https://raw.githubusercontent.com/crystal-nest/mod-fancy-assets/main/curseforge/curseforge512.png" width="14.286%"></a>

[![Bisect Hosting](https://www.bisecthosting.com/partners/custom-banners/d559b544-474c-4109-b861-1b2e6ca6026a.webp "Bisect Hosting")](https://bisecthosting.com/crystalspider)
