![Wiki Banner](images/banner.png)

# Welcome to the plsDonate Wiki

**plsDonate** is a Minecraft plugin designed specifically for Indonesian Minecraft server owners to seamlessly accept donations without the hassle of setting up an external webstore or acquiring complex business licenses for local payment gateways (like Midtrans or Xendit) by simply integrating local streamer donation platform [Tako.id](https://tako.id) into the server, allowing player to make a donation request directly from the in-game command.

## Documentation Index

### Getting Started
* [Installation Guide (Production)](Installation-Production) — Setting up plsDonate on a public VPS, Pterodactyl, or dedicated server.
* [Installation Guide (Testing & Localhost)](Installation-Testing) — Setting up a local test server using ngrok to tunnel Tako.id webhooks.

### Reference Manuals
* [Commands & Permissions](Commands-&-Permissions) — Detailed commands, subcommands, arguments, and permission node mappings.
* [PlaceholderAPI Integration](PlaceholderAPI) — Complete list of placeholders for scoreboards, chat, and holograms.
* [Email & SMTP Setup](Email-Configuration) — How to configure dynamic email templates and multi-host fallback systems.
* [Discord Notifications](Discord-Notifications) — Send customizable donation embeds to one or more Discord channels.
* [Donation Triggers](Donation-Triggers) — Set up advanced math expressions, player conditions, and offline reward execution logic.

---

### Background story

**plsDonate** started as a side project built with [Skript](https://github.com/SkriptLang/Skript), alongside [Skript-Reflect](https://github.com/SkriptLang/skript-reflect) and [SkBee](https://github.com/ShaneBeee/SkBee). It somehow grew into one of my most complex Skript projects, with SQLite Database, cool bedrock forms, an HTTP server, and a configurable config.yml just like a real plugin. After five months, I looked at my code at 1 AM and thought, _"Why am I doing this? Why not just make it a real plugin?"_ That's how the plsDonate plugin was born. You can check out the original Skript version [here](https://gist.github.com/SatuSattr/f3d9ef53311f55b0f49db6ece305410b) tho i dont know if it still works or no lol.

---

## What we offer

<table>
<tr>
<td width="60">
<img src="https://i.imgur.com/taDjJcc.png" width="120" alt="Flexible">
</td>
<td>

<b>Donation Triggers</b><br>
Execute commands automatically whenever a donation is received.
Equiped with conditional and mathematical effect in every trigger.

</td>
</tr>

<tr>
<td width="60">
<img src="https://i.imgur.com/EtPNpT4.png" width="120" alt="Setup">
</td>
<td>

<b>Tako Integration</b><br>
Skip complicated payment gateway registration. Simply create a Tako.id account, paste your API credentials, and start accepting donations within minutes.

</td>
</tr>

<tr>
<td width="60">
<img src="https://i.imgur.com/q7A0UJD.png" width="120" alt="Flow">
</td>
<td>

<b>Seamless Player Experience</b><br>
Players create donation requests directly in-game. Payment links are automatically delivered to their email without requiring external forms.

</td>
</tr>
</table>

And more!

---

## Cross Platform Support

**plsDonate** offers a native experience for both Java and Bedrock. Bedrock players connected through [GeyserMC](https://geysermc.org/) and [Floodgate](https://geysermc.org/wiki/floodgate/) will automatically receive beautiful interactive forms, while Java players using interactive chat-based interface.

<table>
<tr>
<th align="center"> Bedrock Edition</th>
<th align="center"> Java Edition</th>
</tr>
<tr>
<td align="center">
<img src="https://i.imgur.com/XIRBBWM.png" width="350" alt="Bedrock Screenshot">
</td>
<td align="center">
<img src="https://i.imgur.com/BR7kEDc.png" width="350" alt="Java Screenshot">
</td>
</tr>
</table>

---

## Requirements

- **Paper** 1.21 - 26.1
- **Java** 21+
- A **[Tako](https://tako.id/)** account with a creator account registered
- _Optional_ — [GeyserMC](https://geysermc.org/) + [Floodgate](https://geysermc.org/wiki/floodgate/) for Bedrock support
- _Optional_ — [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) for `%plsdonate_*%` placeholders
