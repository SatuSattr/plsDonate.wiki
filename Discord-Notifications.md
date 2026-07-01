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

| Placeholder | Description | Example |
| :--- | :--- | :--- |
| `{PLAYER}` | Donor's Minecraft username | `Sattr` |
| `{AMOUNT}` | Raw donation amount | `50000` |
| `{AMOUNT_FORMATTED}` | Formatted amount (locale-aware) | `50.000` |
| `{MESSAGE}` | Optional message from the donor | `Keep it up!` |
| `{METHOD}` | Payment method | `GoPay` |
| `{ID}` | Internal transaction ID | `a1b2c3d4` |
| `{DATE}` | Date and time the donation was received | `2026-07-01 20:00` |
| `{PLAYER_HEAD}` | URL of the donor's avatar image | `https://...` |

> [!NOTE]
> If a field's resolved value is empty (e.g. `{MESSAGE}` when no message was given), the entire field row is automatically hidden from the embed.

---

## 3. Embed Field Reference

| Field | Description |
| :--- | :--- |
| `color` | Left-bar accent color as a hex code (e.g. `"#FFD700"`). Leave blank to omit. |
| `author.name` | Small text line at the very top of the embed. |
| `author.icon-url` | Small icon shown next to the author name. Supports `{PLAYER_HEAD}` or any image URL. |
| `title` | Large bold heading below the author line. Leave blank to omit. |
| `description` | Main body text. Supports Discord markdown (`**bold**`, `*italic*`). |
| `thumbnail` | Small image at the top-right corner of the embed. |
| `image` | Large full-width image below the fields. Good for a server banner. Leave blank to omit. |
| `fields` | List of inline or block key-value rows. Set `inline: true` to place fields side by side. |
| `footer.text` | Small text at the bottom of the embed. |
| `footer.icon-url` | Small icon shown next to the footer text. |
| `footer.timestamp` | Set to `true` to append the donation timestamp to the footer. |

---

## 4. Testing the Integration

Use the built-in test command to send a sample embed to all configured webhooks without needing a real donation:

```
/pdn testdiscord
```

Requires the `plsdonate.admin.testdiscord` permission. The console will report how many webhooks the test was dispatched to, and any connection errors will be printed there as well.
