# Mo’Afks

![Mo’Afks: step away, stay safe](https://raw.githubusercontent.com/MairwunNx/moafks/master/media/hero.webp)

🛡️ **Mo’Afks** lets players step away without worry. Type `/afk`, or stand idle for a few minutes, and your character goes into a safe AFK mode: nothing hurts or pushes you, mobs leave you alone, and you don’t keep the night from passing. Move, and you’re back.

## What you get

- 🛡️ **Nothing hurts or moves an AFK player:** no damage, fire, drowning, or hunger, no knockback, and projectiles fly through. A fall into the void brings them back.
- 👻 **Mobs leave them alone:** nothing targets them, wardens don’t hear them, phantoms don’t come, and Bad Omen doesn’t start a raid.
- 🌙 **AFK players don’t block the night.** One friend away from the keyboard no longer keeps everyone in the dark.
- ⚖️ **The protection doesn’t pay off.** Nobody goes AFK mid-fight, mid-fall, or with a mob on their heels, and AFK players pick up no items or experience.
- 🔙 **Coming back is up to the player.** A key press, a click, or a chat line brings them back. Water and pistons don’t. A dangerous spot moves them somewhere safe.
- 🌍 **Every player reads their own language,** picked by IP or by their own choice. English, Russian, Spanish, Portuguese, and German come bundled.
- ✨ **Everyone sees who’s away:** a ring of particles and an [AFK] mark. Add a time limit with a kick if you want one. Vanished players stay hidden.
- 🧩 **It fits your server:** PlaceholderAPI, TAB, MiniPlaceholders, Plan, WorldAPI, and Allay if you have them, a Grafana dashboard, and `/moafks reload` without a restart.

<p align="center"><img src="https://raw.githubusercontent.com/MairwunNx/moafks/master/media/screenshots/afk.gif" width="760" alt="Lena types /afk making dinner, a ring of particles appears around her, and zombies and a skeleton walk up and leave her alone">
  <br><sub>Lena types <code>/afk making dinner</code>, and the mobs that come leave her alone</sub></p>

## Get started

1. Put the jar in `plugins/` of a Paper 26.3 server on Java 25. With [itzg/minecraft-server](https://docker-minecraft-server.readthedocs.io), add `moafks` to `MODRINTH_PROJECTS` instead.
2. Restart the server, join, and type `/afk making dinner`.
3. Read [First steps](https://github.com/MairwunNx/moafks/wiki/First-steps) to set the idle timer and the kick.

## Documentation

The [wiki](https://github.com/MairwunNx/moafks/wiki) explains everything else: [commands and permissions](https://github.com/MairwunNx/moafks/wiki/Commands-and-permissions), [configuration](https://github.com/MairwunNx/moafks/wiki/Configuration), [languages](https://github.com/MairwunNx/moafks/wiki/Languages), [PlaceholderAPI, TAB, MiniPlaceholders, Plan, WorldAPI, and Allay](https://github.com/MairwunNx/moafks/wiki/Integrations), and the [FAQ](https://github.com/MairwunNx/moafks/wiki/FAQ). Source code and issues live on [GitHub](https://github.com/MairwunNx/moafks).

## Related projects

- **[Moonlands](https://minecraft.mairwunnx.com)** – the hard-survival server where all of these run.
- **[WorldAPI](https://github.com/MairwunNx/minecraft-worldapi)** – REST and WebSocket API to the world, players, and stats of a Paper, Fabric, or NeoForge server.
- **[Minecraft MCP](https://github.com/MairwunNx/minecraft-mcp)** – lets an AI client read and run a server through WorldAPI.
- **[Allay](https://github.com/allay-ai/minecraft)** – an AI helper in the game: ask with `/ask`, right in the chat.
- **[Allay Server](https://github.com/allay-ai/server)** – the backend behind Allay.
- **[Mo’Joins](https://github.com/MairwunNx/mojoins)** – join and quit messages in each player’s language.
- **[Mo’Bosses](https://github.com/MairwunNx/mobosses)** – monsters that spawn as bosses with classes, abilities, and loot.
- **[minecraft-exporter](https://github.com/MairwunNx/minecraft-exporter)** – Prometheus metrics from WorldAPI.
- **[minecraft-grafana](https://github.com/MairwunNx/minecraft-grafana)** – the Grafana dashboard for WorldAPI.

[IP Geolocation by DB-IP](https://db-ip.com), licensed under CC BY 4.0.

> Made by Pavel Erokhin (Павел Ерохин), aka mairwunnx.
