# ZoneDiscord

<img src="avatar-400.png" width="160" alt="ZoneDiscord">

Server-side bridge between Minecraft and Discord: two-way chat, account linking, event alerts, slash commands, giveaways and rank roles.

**Version / Versión:** 1.0.0-beta6 · Minecraft 1.20.1 · Forge · Java 17

[CurseForge](https://www.curseforge.com/projects/1901097) — the page opens to the public once CurseForge approves it. / La página se abre al público cuando CurseForge la apruebe.

Connect your server to your Discord community. **Server-side only:** players do not install anything.

### What it adds

- **Two-way chat** between the game and a Discord channel, with mentions disabled for safety.
- **Event alerts:** bosses, achievements, seasons and more, each one sent to the channel you choose.
- **Account linking** with a one-time code, and an optional reward.
- **Slash commands:** `/online`, `/stats`, `/top`, `/avisos` and others.
- **Community tools:** live status and ranking panels, daily and weekly summaries, giveaways and streaks.
- **Roles** by rank and progress, with optional two-way rank sync.

### How to use it

You need your own Discord bot. Put its token and your server ID in `config/zonediscord/zonediscord.toml`, choose channels, and route events in `eventos.toml`. **Never share your bot token.** Players link with `/discord vincular`; admins check everything with `/discord admin estado`.

### Good to know

No other mod is required. Levels, ranks, tower and similar data appear if the matching Zone mods are installed. This project is not affiliated with Discord Inc.

**Forge 1.20.1.** Install the JAR on the server only. In-game text is in Spanish. This is a beta: back up your world before installing it.

---

## Español

Conecta tu servidor con tu comunidad de Discord. **Solo va en el servidor:** los jugadores no instalan nada.

### Qué añade

- **Chat en los dos sentidos**, con las menciones desactivadas por seguridad.
- **Avisos:** jefes, logros, temporadas y más, cada uno al canal que elijas.
- **Vinculación** con un código de un solo uso y premio opcional.
- **Comandos de barra:** `/online`, `/stats`, `/top`, `/avisos` y otros.
- **Comunidad:** paneles de estado y ranking, resúmenes, sorteos y rachas.
- **Roles** por rango y progreso, con sincronización opcional.

### Cómo se usa

Necesitas tu propio bot de Discord. Pon su token y el ID del servidor en `config/zonediscord/zonediscord.toml` y reparte los avisos en `eventos.toml`. **No compartas nunca el token.** Se vincula con `/discord vincular`.

### Ten en cuenta

No necesita otros mods. Este proyecto no está afiliado a Discord Inc.

**Forge 1.20.1.** Instala el JAR solo en el servidor. Es una beta: haz una copia de tu mundo antes de instalarla.

## Rights / Derechos

Original ZONE code and artwork © Elgochogms. All Rights Reserved. This repository contains public documentation only. / Código y arte originales ZONE © Elgochogms. Este repositorio contiene solo documentación pública.
