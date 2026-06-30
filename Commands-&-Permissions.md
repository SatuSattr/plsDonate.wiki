# Commands & Permissions

This page lists all the commands and permission nodes available in **plsDonate**. The plugin uses two main command sets: `/donate` for players to make donation requests and `/plsdonate` (alias: `/pdn`) for administrators to manage configurations and the donation ledger.

## Commands Summary

<table>
  <thead>
    <tr>
      <th align="center">No</th>
      <th align="left">Command</th>
      <th align="left">Description</th>
      <th align="left">Permission</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">1</td>
      <td><code>/donate &lt;amount&gt; &lt;email&gt; &lt;method&gt; [msg]</code></td>
      <td>Start a donation request in-game</td>
      <td><code>plsdonate.donate.request</code></td>
    </tr>
    <tr>
      <td align="center">2</td>
      <td><code>/donate top [page]</code></td>
      <td>Show the top donators</td>
      <td><code>plsdonate.donate.top</code></td>
    </tr>
    <tr>
      <td align="center">3</td>
      <td><code>/donate milestone</code></td>
      <td>Show progress toward the donation goal</td>
      <td><code>plsdonate.donate.milestone</code></td>
    </tr>
    <tr>
      <td align="center">4</td>
      <td><code>/donate help</code></td>
      <td>Show help in using the /donate command</td>
      <td><code>plsdonate.donate.help</code></td>
    </tr>
    <tr>
      <td align="center">5</td>
      <td><code>/pdn leaderboard [page]</code></td>
      <td>Show the top donators (alias: <code>/pdn top</code>) <em>(admin)</em></td>
      <td><code>plsdonate.donate.top</code></td>
    </tr>
    <tr>
      <td align="center">6</td>
      <td><code>/pdn milestone</code></td>
      <td>Show progress toward the donation goal <em>(admin)</em></td>
      <td><code>plsdonate.donate.milestone</code></td>
    </tr>
    <tr>
      <td align="center">7</td>
      <td><code>/pdn help</code></td>
      <td>List available commands <em>(admin)</em></td>
      <td><code>plsdonate.admin.help</code></td>
    </tr>
    <tr>
      <td align="center">8</td>
      <td><code>/pdn transaction</code></td>
      <td>Manage transaction records <em>(admin)</em></td>
      <td><code>plsdonate.admin.transaction</code></td>
    </tr>
    <tr>
      <td align="center">9</td>
      <td><code>/pdn fakedonate &lt;amount&gt; &lt;email&gt; &lt;method&gt; [msg]</code></td>
      <td>Simulate a sandbox donation, excluded from stats <em>(admin)</em></td>
      <td><code>plsdonate.admin.fakedonate</code></td>
    </tr>
    <tr>
      <td align="center">10</td>
      <td><code>/pdn pushdonate &lt;amount&gt; &lt;email&gt; &lt;method&gt; [msg]</code></td>
      <td>Simulate a real donation, included in stats <em>(admin)</em></td>
      <td><code>plsdonate.admin.pushdonate</code></td>
    </tr>
    <tr>
      <td align="center">11</td>
      <td><code>/pdn reload</code></td>
      <td>Reload the configuration <em>(admin)</em></td>
      <td><code>plsdonate.admin.reload</code></td>
    </tr>
  </tbody>
</table>

---

## Player Commands
These commands are intended for general players. By default, regular players have access to all of them.

### 1. `/donate <amount> <email> <method> [message]`
Initiates a donation request in-game. 
* **Usage:** `/donate <amount> <email> <method> [message]`
* **Permission:** `plsdonate.donate.request` *(Default: true)*
* **Parameters:**
  * `<amount>`: The numeric amount to donate (e.g. `50000`). Respects minimum and maximum limits defined in `config.yml`.
  * `<email>`: A valid email address where the payment link will be sent.
  * `<method>`: The payment method to use. Supported options:
    * `qris` (Minimum amount configured in `config.yml`, default `1000`)
    * `gopay` (Minimum Rp10.000)
    * `paypal` (Minimum Rp50.000)
  * `[message]`: *(Optional)* A message to attach to the donation, which can be displayed in-game or checked in reward triggers.
* **Bedrock Support:** Bedrock Edition players connected via Geyser & Floodgate will automatically receive a beautiful native confirmation form (GUI) instead of a chat-based verification system.

### 2. `/donate help`
Displays the help menu listing available commands and syntax for players.
* **Usage:** `/donate help`
* **Permission:** `plsdonate.donate.help` *(Default: true)*

### 3. `/donate top [page]`
Displays the paginated leaderboard of top donators on the server.
* **Usage:** `/donate top [page]` or `/donate leaderboard [page]`
* **Permission:** `plsdonate.donate.top` *(Default: true)*

### 4. `/donate milestone`
Displays the progress toward the current donation goal, including the total collected, the target, percentage, and a visual progress bar.
* **Usage:** `/donate milestone`
* **Permission:** `plsdonate.donate.milestone` *(Default: true)*

---

## Admin Commands
Admin commands are prefixed with `/plsdonate` (or the short alias `/pdn`). By default, they require OP status.

### 1. `/pdn help`
Displays a list of all administrative commands and their descriptions.
* **Usage:** `/pdn help`
* **Permission:** `plsdonate.admin.help` *(Default: op)*

### 2. `/pdn reload`
Reloads all plugin configurations (`config.yml`, `triggers.yml`, language files) and restarts the embedded HTTP webhook server to apply changes.
* **Usage:** `/pdn reload`
* **Permission:** `plsdonate.admin.reload` *(Default: op)*

### 3. `/pdn transaction`
Manages the SQLite database transaction ledger. These commands let you track, update, or remove records.
* **Usage:** `/pdn transaction <subcommand>`
* **Permission:** `plsdonate.admin.transaction` *(Default: op)*
* **Subcommands:**
  * `list [page]`: Displays a paginated list of all transaction records, including their ID, donor name, amount, and status. (Includes clickable `[Next Page »]` button).
  * `info <id>`: Displays comprehensive details about a transaction (ID, unique TX-ID, donor name, amount, status, type: Sandbox or Live, date, completion time, and integrity checksum).
  * `delete <id>`: Deletes a transaction from the ledger. (Prompts for confirmation to prevent accidental deletes; shows GUI on Bedrock).
  * `setstatus <id> <status>`: Manually updates a transaction's status. Supported statuses: `PENDING`, `COMPLETED`, `VOID`.
  * `clear <player|all>`: Mass-deletes transactions for a specific player or clears the entire database. (Requires confirmation; shows GUI on Bedrock).

### 4. `/pdn fakedonate <amount> <email> <method> [message]`
Simulates a sandbox donation. This is used for testing reward triggers. It processes commands immediately, but **excludes** the transaction from statistics, leaderboards, and milestones.
* **Usage:** `/pdn fakedonate <amount> <email> <method> [message]`
* **Permission:** `plsdonate.admin.fakedonate` *(Default: op)*

### 5. `/pdn pushdonate <amount> <email> <method> [message]`
Simulates a live donation. This processes reward triggers and **includes** the transaction in all statistics, leaderboards, and milestones. Useful for manual entries or testing production events.
* **Usage:** `/pdn pushdonate <amount> <email> <method> [message]`
* **Permission:** `plsdonate.admin.pushdonate` *(Default: op)*


---

> [!NOTE]
> `/plsdonate` and `/pdn` can be used interchangeably for all administrator commands.
