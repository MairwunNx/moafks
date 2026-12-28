# Changelog

The “Release” workflow takes the notes for a version from its section here, unless you type them into its `changelog` field. The same notes go to GitHub and Modrinth.

## 2.6.0

- Runs on Paper 26.4.1, on its beta builds, and no longer on 26.3: servers still on 26.3 keep Mo’Afks 2.5.5.
- 26.4’s Freezing effect counts as harmful, so frostbites, their ice balls, and potions of Freezing can’t put it on an AFK player. Ice balls fly through them, like every other projectile, and frostbites leave them alone.
- Brittle ice still cracks under an AFK player: the fall does no harm, and on return Mo’Afks moves them off a spot that hurts.

## 2.5.5

- Built against TAB’s API 6.3.0.

## 2.5.4

- Built against Paper 26.3 build 273, Kotlin 2.5.0, and Plan’s API 5.9-R1.5.

## 2.5.3

- Built against Paper 26.3 build 271 and Plan’s API 5.9-R1.4.

## 2.5.2

- Built against Paper 26.3 build 259.

## 2.5.1

- Built against Paper 26.3 build 253 and kotlinx.serialization 1.13.0.

## 2.5.0

- 🤖 **Allay.** With [Allay](https://github.com/allay-ai/minecraft) 6.33 or newer installed, players can ask the AI helper who is AFK and since when, what this server’s AFK rules are, and to put them AFK, with a reason if they like. Anti-abuse still applies: in a fight or while falling, Allay says why not and when to try again. AFK reasons stay out of answers everyone reads (`/askall`), and vanished players never show. With an older Allay the plugin runs as before, and the log says in one line to update Allay.
- Turning the camera now counts from where it pointed when AFK began, so a small turn right after `/afk` no longer brings a player back.
- 🌐 **AFK on request through WorldAPI.** With WorldAPI 4.6.0 or newer, a client with `players:moderate`, like the MCP server, can put an online player into AFK with `POST /extensions/moafks/players/{player}/afk` (an optional `reason` in the body) and take them out with `DELETE` on the same path. Anti-abuse still applies, and WorldAPI’s audit log keeps every call. On WorldAPI 4.5 the numbers work as before, and the log asks in one line for 4.6.0 for these two.

## 2.4.0

- 🌐 **WorldAPI 4.5.0.** Mo’Afks now shares its numbers through WorldAPI’s expansion API 2, so it needs WorldAPI 4.5.0 or newer for `/extensions/moafks`. With an older WorldAPI the plugin runs as before, without its WorldAPI data, and the log says in one line to update WorldAPI. The paths and fields stay the same, so the Grafana dashboard keeps working.
- 📖 `GET /extensions` now describes each resource: its parameters (the player, the board, `limit` from 1 to 500) and the fields it answers with, so clients and the MCP server learn them without the wiki.
- A board other than `time` or `entries` now answers 400 instead of 404, and a player WorldAPI doesn’t know answers its own 404.

## 2.3.0

- 🌐 **WorldAPI.** With WorldAPI 3.4.0 or newer installed, Mo’Afks shares its numbers under `/extensions/moafks`: the server’s totals (`stats`), who is AFK now (`afk`), each player’s numbers (`players/{player}`), and boards of time AFK and times AFK (`leaderboards/time`, `leaderboards/entries`) in the shape of WorldAPI’s own leaderboards. WorldAPI is optional.
- 📈 **A Grafana dashboard.** Each release carries `moafks.json`, a dashboard over those numbers through the Infinity data source: AFK now, times AFK and how, time AFK, and both boards. Pick your WorldAPI’s Infinity data source in its `worldapi` variable.
- 📊 **More in Plan.** A player’s Plugins tab shows how many times they went AFK with `/afk` and by idling; the Plugins Overview adds the server’s time AFK, times AFK, and both kinds.
- 💾 Every player’s AFK totals now also live in `plugins/MoAfks/stats.yml`, so Plan and WorldAPI know players who are offline. The file fills from each player’s own data as they join. Times AFK by `/afk` and by idling count from this version on.
- 📉 **bStats.** Mo’Afks reports anonymous counts to bStats: the languages it picks and how, times players went AFK and how, and minutes AFK. `metrics: false` in `config.yml` turns it off; bStats’ own `plugins/bStats/config.yml` turns it off for every plugin.

## 2.2.4

- Built against the Paper API for 26.3 build 245, the newest stable one.

## 2.2.3

- Built against the Paper API for 26.3 build 237, the newest stable one.

## 2.2.2

- Built against the Paper API for 26.3 build 223, the newest stable one, and kotlinx.serialization 1.12.0.

## 2.2.1

- Built against the Paper API for 26.3 build 205, the newest stable one.

## 2.2.0

- 🗣️ **Each player picks their language.** `/moafks language` lists the languages by their own names, and a click picks one; `/moafks language <code>` sets it, and `/moafks language auto` hands the choice back to the plugin. The choice beats the IP and the game language, stays in the player’s data across restarts, and every player can use it. `/moafks` without `moafks.admin` shows the same list.
- New messages in `lang/`: `language_list_auto`, `language_list_chosen`, `language_entry`, `language_entry_current`, `language_set`, `language_auto`, and `language_unknown`. `usage` now mentions `/moafks language`. If you keep your own language files, add these keys; until then they come from the bundled English.

## 2.1.1

- 🐛 **AFK players can’t be pushed anymore.** Walking into an AFK player used to shove them aside: the server had collision off, but the AFK player’s own client didn’t know and moved them away. Now their team tells every client, so other players walk through them. With TAB, Mo’Afks sets the rule through TAB’s API; without it, AFK players join the `moafks_afk` team, which exists only while someone is AFK. A player already in another team keeps it.

## 2.1.0

- 📊 **Plan.** With Plan installed, its Plugins Overview shows who is AFK now, for how long, and why. A player’s Plugins tab shows whether they’re AFK, their time AFK across all sessions, and how many times they went AFK; the players table gets AFK now and time AFK as columns. Plan counts AFK time as play time, so this tells the two apart. Plan is optional.
- Mo’Afks now counts how many times each player went AFK, kept with their AFK time in the player’s data.
- 🧩 **MiniPlaceholders.** With MiniPlaceholders installed, `<moafks_afk>`, `<moafks_afk_time>`, `<moafks_afk_total>`, `<moafks_reason>`, and `<moafks_tag>` work wherever it does, and Mo’Afks’ messages fill in other plugins’ MiniPlaceholders tags for the player they’re about. MiniPlaceholders is optional.
- 🫥 **Vanished players stay hidden.** With SuperVanish, PremiumVanish, Essentials, or any vanish plugin that marks players the usual way, nobody else hears a vanished player go AFK or come back. Their name gets no [AFK] mark, the particle ring shows only to them, `%moafks_afk%` reads false and `%moafks_tag%` empty, and Plan leaves them out. Their own protection and messages stay.

## 2.0.0

A rewrite for Paper 26.3 and Java 25.

- 🌍 **Each player reads their own language.** The plugin finds the player’s country by IP, with DB-IP’s free database, and picks a language for it: English, Russian, Spanish, Portuguese, or German. When the country isn’t listed, it takes the language set in the game. Broadcasts reach everyone in their own language.
- 📨 **Messages live in `lang/<language>.yml`**, apart from the settings. New: why `/afk` was refused (a fight, a fall, fire, water, a mob), how long a player was away, the void rescue, and `/moafks list`.
- 🌙 **AFK players no longer block the night** on servers where everyone has to sleep. `sleep_ignored`, on by default.
- 🛡️ **Protection from everything.** Every kind of damage is cancelled now, not only hits, projectiles, explosions, fire, and falls: drowning (air stays), suffocation, freezing, lightning, magic, poison, wither, thorns, the warden’s sonic boom, cramming, and falling blocks too. New: harmful potion effects don’t stick, wardens and sculk don’t hear AFK players, endermen and zombified piglins don’t get angry at them, phantoms don’t spawn for them, fishing rods can’t reel them in, ender pearls fly through them, boats and minecarts can’t pick them up, and Bad Omen doesn’t start a raid. Each group has a switch in `protection`.
- 🕳️ **The void no longer traps a player.** 1.x cancelled void damage and left them falling forever; now they’re taken back to where they went AFK.
- ⚖️ **The protection doesn’t pay off.** No AFK while on fire, freezing, in water or lava, or with a mob on your heels, on top of fights and falls; idle players wait until it’s over. AFK players don’t pick up items or experience (`gains`), and with hunger frozen, health doesn’t regenerate for free either.
- 🔙 **Coming back means doing something.** Activity comes from the keys a player presses, so being pushed by water, a piston, or a minecart no longer ends AFK, and AFK pools no longer keep anyone from going AFK. New triggers in `exit_triggers`, each a switch: turning the camera past `look_degrees`, jumping, sneaking, sprinting, attacks, clicks, blocks, inventories, dropping, swapping hands, and the held slot.
- 🧩 **PlaceholderAPI.** `%moafks_afk%`, `%moafks_afk_time%`, `%moafks_afk_total%` (to leave AFK time out of play time), `%moafks_reason%`, and `%moafks_tag%` for TAB and scoreboards; `<papi:name>` in messages. PlaceholderAPI is optional.
- 🏷️ **The [AFK] mark goes on the player list only**, set in `effects.nickname.mark`. The display name no longer changes, so other plugins’ messages don’t carry the mark. If TAB formats the list, turn the mark off and use `%moafks_tag%`.
- ⚙️ **`/moafks reload` reloads the files** instead of restarting the plugin, and AFK players stay AFK under the new settings. `/moafks list` shows who is AFK; `/moafks locale [player]` shows a player’s language and why. The admin commands need `moafks.admin`; `moafks.reload` still works.
- **A 1.x config still loads.** Every key has a default, an unknown sound or particle logs a warning, and the `prevents` and `exit_triggers` lists turn into the new switches. Its messages and sound keys are ignored: move your texts to `lang/` and your sounds to `sounds`. The idle time keeps your value; the new default is 300 seconds instead of 60.

Fixes:

- `/moafks reload` dropped every AFK player without lifting their protection, so they stayed unpushable and ignored for sleep until they rejoined. With `enabled: false`, it switched every listener off until a restart. A player who stayed idle through a reload never went AFK, because the idle timers were lost.
- Exiting AFK somewhere the old safe-spot check didn’t like, such as a carpet, a snow layer, or water, could teleport the player to the world spawn. Now only lava, fire, powder snow, magma, and walls count as unsafe, and when nothing safe is near, the player stays put.
- A fall that happened during AFK hurt the player right after they came back. Fall distance and freezing now reset on return.
- `/moafks:afk` while AFK ended AFK and then started it again.
- Kicked players kept their warnings and timers in memory, and players who left stayed in the activity and combat maps.
- Messages were built once, in one language, for everyone; now each reader gets their own. An AFK reason can’t inject MiniMessage tags.
- The `moafks_noclip` scoreboard team, which could outlive a crash in the world save, is gone and removed on start.

## 1.1.1

- More warnings in the last seconds before the limit.
- Return messages no longer repeat the AFK reason.
- Placeholders render through MiniMessage.

## 1.1.0

- Separate messages for `/afk` with and without a reason.
- Auto-AFK picks up idle players more reliably.

## 1.0.1

- Loads after the worlds.

## 1.0.0

- First release: `/afk [reason]`, auto-AFK on idling, protection from damage, hunger, mobs, knockback, and collision, particles and a name mark, a time limit with warnings, and no AFK in a fight or a fall.
