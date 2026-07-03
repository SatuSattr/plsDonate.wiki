This page explains how to configure the Discord webhook notification system in **plsDonate**. When enabled, the plugin sends a fully customizable embed to one or more Discord channels every time a live donation is received.

---

## Configuration Overview

The Discord settings are located in the `discord` section of your `config.yml`:

```yaml
discord:
  enabled: false

  # One or more Discord webhook URLs. Every listed webhook receives the embed.
  webhooks:
    - "https://discord.com/api/webhooks/ID/TOKEN"

  embed:
    color: "#FFD700"
    author:
      icon-url: "{PLAYER_HEAD}"
      name: "New Donation!"
    title: ""
    description: "**{PLAYER}** just donated **Rp{AMOUNT_FORMATTED}**!"
    thumbnail: "{PLAYER_HEAD}"
    image: ""
    fields:
      - name: "Amount"
        value: "Rp{AMOUNT_FORMATTED}"
        inline: true
      - name: "Method"
        value: "{METHOD}"
        inline: true
      - name: "Message"
        value: "{MESSAGE}"
        inline: false
    footer:
      icon-url: "https://imgur.com/tnfqsHW"
      text: "plsDonate"
      timestamp: true
```

---

## 1. Getting a Webhook URL

1. Open your Discord server and go to the channel you want notifications in.
2. Click the **gear icon** next to the channel name to open **Channel Settings**.
3. Navigate to **Integrations** → **Webhooks** → **New Webhook**.
4. Give it a name, optionally set an avatar, then click **Copy Webhook URL**.
5. Paste the URL into the `webhooks` list in `config.yml`.

You can add multiple URLs to send the embed to several channels or servers at once:

```yaml
webhooks:
  - "https://discord.com/api/webhooks/111/AAA"
  - "https://discord.com/api/webhooks/222/BBB"
```

---

## 2. Available Placeholders

These placeholders can be used in any text or URL field inside the `embed` block:

**Data placeholders** — work in any text or URL field:

<table>
  <thead>
    <tr>
      <th align="left">Placeholder</th>
      <th align="left">Description</th>
      <th align="left">Example</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>{PLAYER}</code></td>
      <td>Donor's Minecraft username</td>
      <td><code>Sattr</code></td>
    </tr>
    <tr>
      <td><code>{AMOUNT}</code></td>
      <td>Raw donation amount</td>
      <td><code>50000</code></td>
    </tr>
    <tr>
      <td><code>{AMOUNT_FORMATTED}</code></td>
      <td>Formatted amount (locale-aware)</td>
      <td><code>50.000</code></td>
    </tr>
    <tr>
      <td><code>{MESSAGE}</code></td>
      <td>Optional message from the donor</td>
      <td><code>Keep it up!</code></td>
    </tr>
    <tr>
      <td><code>{METHOD}</code></td>
      <td>Payment method</td>
      <td><code>GoPay</code></td>
    </tr>
    <tr>
      <td><code>{ID}</code></td>
      <td>Internal transaction ID</td>
      <td><code>a1b2c3d4</code></td>
    </tr>
    <tr>
      <td><code>{DATE}</code></td>
      <td>Date and time the donation was received</td>
      <td><code>2026-07-01 20:00</code></td>
    </tr>
  </tbody>
</table>

**Head/image placeholders** — work in URL fields (`thumbnail`, `image`, `author.icon-url`, `footer.icon-url`) and in text fields:

<table>
  <thead>
    <tr>
      <th align="left">Placeholder</th>
      <th align="left">Description</th>
      <th align="left">Example</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>{PLAYER_HEAD}</code></td>
      <td>Donor's head image at 256 px</td>
      <td><code>https://visage.surgeplay.com/face/Arabella</code></td>
    </tr>
    <tr>
      <td><code>{PLAYER_HEAD_&lt;size&gt;}</code></td>
      <td>Donor's head at a custom size (8–512 px)</td>
      <td><code>https://visage.surgeplay.com/face/128/Arabella</code></td>
    </tr>
    <tr>
      <td><code>{PLAYER_HEAD_SKIN_RESTORER}</code></td>
      <td>Donor's head using their active SkinsRestorer skin at 256 px. Falls back to <code>{PLAYER_HEAD}</code> if SkinsRestorer is not installed or the player is offline.</td>
      <td><code>https://visage.surgeplay.com/face/&lt;TextureId&gt;</code></td>
    </tr>
    <tr>
      <td><code>{PLAYER_HEAD_SKIN_RESTORER_&lt;size&gt;}</code></td>
      <td>Same as above at a custom size (8–512 px)</td>
      <td><code>https://visage.surgeplay.com/face/128/&lt;TextureId&gt;</code></td>
    </tr>
    <tr>
      <td><code>{SKIN_TEXTURE_ID_SKIN_RESTORER}</code></td>
      <td>Raw Mojang texture hash from SkinsRestorer (e.g. <code>a3b4c5d6...</code>). Safe in URL fields — hex only, no encoding needed. Returns empty string if SkinsRestorer is not installed or the player is offline.</td>
      <td><code>a3b4c5d6e7f8...</code></td>
    </tr>
  </tbody>
</table>

> [!NOTE]
> If a field's resolved value is empty (e.g. `{MESSAGE}` when no message was given), the entire field row is automatically hidden from the embed.

---

## 3. Embed Field Reference

<table>
  <thead>
    <tr>
      <th align="left">Field</th>
      <th align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>color</code></td>
      <td>Left-bar accent color as a hex code (e.g. <code>"#FFD700"</code>). Leave blank to omit.</td>
    </tr>
    <tr>
      <td><code>author.name</code></td>
      <td>Small text line at the very top of the embed.</td>
    </tr>
    <tr>
      <td><code>author.icon-url</code></td>
      <td>Small icon shown next to the author name. Supports <code>{PLAYER_HEAD}</code> or any image URL.</td>
    </tr>
    <tr>
      <td><code>title</code></td>
      <td>Large bold heading below the author line. Leave blank to omit.</td>
    </tr>
    <tr>
      <td><code>description</code></td>
      <td>Main body text. Supports Discord markdown (<code>**bold**</code>, <code>*italic*</code>).</td>
    </tr>
    <tr>
      <td><code>thumbnail</code></td>
      <td>Small image at the top-right corner of the embed.</td>
    </tr>
    <tr>
      <td><code>image</code></td>
      <td>Large full-width image below the fields. Good for a server banner. Leave blank to omit.</td>
    </tr>
    <tr>
      <td><code>fields</code></td>
      <td>List of inline or block key-value rows. Set <code>inline: true</code> to place fields side by side.</td>
    </tr>
    <tr>
      <td><code>footer.text</code></td>
      <td>Small text at the bottom of the embed.</td>
    </tr>
    <tr>
      <td><code>footer.icon-url</code></td>
      <td>Small icon shown next to the footer text.</td>
    </tr>
    <tr>
      <td><code>footer.timestamp</code></td>
      <td>Set to <code>true</code> to append the donation timestamp to the footer.</td>
    </tr>
  </tbody>
</table>

---

## 4. Testing the Integration

Use the built-in test command to send a sample embed to all configured webhooks without needing a real donation:

```
/pdn testdiscord
```

Requires the `plsdonate.admin.testdiscord` permission. The console will report how many webhooks the test was dispatched to, and any connection errors will be printed there as well.
