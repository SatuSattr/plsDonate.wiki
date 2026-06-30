# Donation Triggers

The **Donation Triggers** system in **plsDonate** allows you to automate rewards on your server by executing console commands when a successful donation is received. By configuring conditions and mathematical scaling, you can automate rank purchases, item distribution, and currency additions.

---

## 1. Core Properties of a Trigger

Each trigger is defined inside your `triggers.yml` file under a unique key. A trigger consists of the following attributes:

| Property | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | Boolean | Yes | Activates or deactivates the trigger. |
| `conditions` | List | No | A list of expression checks. The trigger will only run if **all** conditions evaluate to true. If omitted or empty, the trigger runs on every donation. |
| `commands` | List | Yes | A list of console commands to execute when conditions are met. |
| `require_online` | Boolean | No | If `true`, rewards are held in queue if the player is offline, then executed immediately upon their next login. If `false`, commands are executed instantly regardless of player online status. |

---

## 2. Variables & Placeholders

The system automatically replaces these placeholders in both `conditions` and `commands` at runtime:

*   **`{player}`**: The Minecraft username of the donor. 
*   **`{amount}`**: The raw numerical donation value (e.g., `50000`).
*   **`{amount_formatted}`**: The formatted currency value (e.g., `50.000` based on locale).
*   **`{message}`**: The custom donation message written by the player.
*   **`{method}`**: The payment method used (e.g., `QRIS`, `GoPay`, `PayPal`).
*   **`{id}`**: The unique transaction ID.

---

## 3. Condition Syntax & Operators

Conditions follow the format: `<left_operand> <operator> <right_operand>`. 

The system evaluates the operands as numbers first. If they cannot be parsed as numbers, it falls back to string comparison. Single or double quotes are stripped from the operands during evaluation.

### Supported Operators

| Operator | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `==` | Math / String | Evaluates equality (case-insensitive for strings). | `"{method} == 'QRIS'"` |
| `!=` | Math / String | Evaluates inequality (case-insensitive for strings). | `"{amount} != 10000"` |
| `>` | Math | Evaluates if left is strictly greater than right. | `"{amount} > 50000"` |
| `>=` | Math | Evaluates if left is greater than or equal to right. | `"{amount} >= 100000"` |
| `<` | Math | Evaluates if left is strictly less than right. | `"{amount} < 5000"` |
| `<=` | Math | Evaluates if left is less than or equal to right. | `"{amount} <= 20000"` |
| `contains` | String | Evaluates if the left string contains the right string. | `"{message} contains 'unban'"` |
| `!contains` | String | Evaluates if the left string does not contain the right. | `"{message} !contains 'vip'"` |
| `has_permission` | Permission | Checks if the online player has a permission node. | `"{player} has_permission 'group.vip'"` |
| `!has_permission` | Permission | Checks if the player does not have a permission node. | `"{player} !has_permission 'group.mvp'"` |

> [!IMPORTANT]
> If a player is offline and a trigger uses `has_permission`, it will evaluate to `false`. Conversely, `!has_permission` will evaluate to `true` if the player is offline.

---

## 4. Mathematical Expressions

You can perform inline mathematical calculations in your commands by wrapping them in `{math: <expression>}`.

### Supported Operators & Functions
*   **Basic Arithmetic:** `+` (addition), `-` (subtraction), `*` (multiplication), `/` (division), `%` (modulo).
*   **Parentheses:** `()` to control order of operations.
*   **Rounding Functions:**
    *   `floor(x)`: Rounds down to the nearest whole number (e.g., `floor(1.9)` $\rightarrow$ `1`).
    *   `ceil(x)`: Rounds up to the nearest whole number (e.g., `ceil(1.1)` $\rightarrow$ `2`).
    *   `round(x)`: Rounds to the nearest whole number (e.g., `round(1.5)` $\rightarrow$ `2`).

### Example
To reward a player with 1 Diamond per 10,000 units donated:
```yaml
commands:
  - "minecraft:give {player} diamond {math: floor({amount} / 10000)}"
```

---

## 5. Security & Best Practices

### Command Injection Prevention
To prevent malicious players from entering symbols or console commands inside their name or custom messages, **plsDonate** automatically escapes double quotes (`"`) and backslashes (`\`) before parsing.

### Vanilla Command Namespacing
To avoid command collisions or format overrides caused by plugins like EssentialsX (e.g., changing the syntax of `/give`), it is highly recommended to prefix all vanilla commands with `minecraft:`.
*   **Correct:** `minecraft:give {player} iron_ingot 1`
*   **Incorrect:** `give {player} iron_ingot 1`

---

## 6. Examples

### A. Global Broadcast (Every Donation)
Broadcasting a server-wide thank you notice:
```yaml
triggers:
  broadcast_thank_you:
    enabled: true
    require_online: false
    conditions: []
    commands:
      - 'minecraft:tellraw @a {"text":"[Donation] Thank you ","color":"green","extra":[{"text":"{player}","color":"aqua"},{"text":" for donating ","color":"green"},{"text":"{amount_formatted}","color":"yellow"},{"text":"!","color":"green"}]}'
```

### B. VIP Rank Purchase (Fixed Threshold)
Promoting the player to VIP if they donate 50,000 units or more, and they do not already have the rank:
```yaml
triggers:
  vip_promotion:
    enabled: true
    require_online: true
    conditions:
      - "{amount} >= 50000"
      - "{player} !has_permission 'group.vip'"
    commands:
      - "lp user {player} parent add vip"
      - "minecraft:tellraw @a {\"text\":\"{player} has purchased the VIP rank! Thank you!\",\"color\":\"light_purple\"}"
```

### C. Modulo Reward (QRIS Payment Bonus)
Awarding 5 golden apples only if they use QRIS and donate more than 20,000 units:
```yaml
triggers:
  qris_bonus:
    enabled: true
    require_online: true
    conditions:
      - "{amount} >= 20000"
      - "{method} == 'qris'"
    commands:
      - "minecraft:give {player} golden_apple 5"
```

---

## 7. FAQ

### Q: How does the offline reward system work?
When a trigger is fired while `require_online: true` is set, the plugin checks if the player is currently connected. If the player is offline, the command is saved securely inside the SQLite `offline_triggers` table. The moment the player logs in, the plugin catches the event, extracts the pending commands, runs them safely on the main server thread, and removes them from the database.

### Q: What happens if a math calculation divides by zero?
The recursive expression evaluator will reject non-finite results. In the event of a division by zero, the evaluator logs a warning in the console and falls back to a default return value of `0` to prevent the command from causing server lag or crashes.

### Q: Can players bypass the triggers by entering specific words in messages?
No. The system parses operands outside of quoted strings first. Player messages are fully stripped of outer quotes and sanitized before comparisons are processed, which keeps them from injecting conditional operators.

### Q: Does this support permissions groups from LuckPerms?
Yes. Since the `has_permission` check calls Bukkit's player object natively, it integrates seamlessly with LuckPerms, Vault, or any other standard Spigot permission provider.
