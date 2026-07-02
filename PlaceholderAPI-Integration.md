**plsDonate** features full support for [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/). This integration allows you to dynamically display donation statistics, milestone goals, real-time leaderboard data, and recent donators in chat formats, scoreboards, tablists, or holographic displays.

The placeholder identifier for this plugin is `%plsdonate_*%`.

## Placeholders Summary

<table>
  <thead>
    <tr>
      <th align="center">No</th>
      <th align="left">Placeholder</th>
      <th align="left">Description</th>
      <th align="left">Example Output</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">1</td>
      <td><code>%plsdonate_milestone_title%</code></td>
      <td>The title of the current goal milestone.</td>
      <td><code>June Goal</code></td>
    </tr>
    <tr>
      <td align="center">2</td>
      <td><code>%plsdonate_milestone_current%</code></td>
      <td>The raw total amount donated (+ config offset).</td>
      <td><code>750000</code></td>
    </tr>
    <tr>
      <td align="center">3</td>
      <td><code>%plsdonate_milestone_current_formatted%</code></td>
      <td>The formatted total amount donated (with currency symbols).</td>
      <td><code>Rp750.000</code></td>
    </tr>
    <tr>
      <td align="center">4</td>
      <td><code>%plsdonate_milestone_target%</code></td>
      <td>The formatted target amount of the milestone.</td>
      <td><code>Rp1.000.000</code></td>
    </tr>
    <tr>
      <td align="center">5</td>
      <td><code>%plsdonate_milestone_remaining%</code></td>
      <td>The formatted amount remaining to reach the goal.</td>
      <td><code>Rp250.000</code></td>
    </tr>
    <tr>
      <td align="center">6</td>
      <td><code>%plsdonate_milestone_percent%</code></td>
      <td>The goal completion percentage (capped at 100%).</td>
      <td><code>75.0</code></td>
    </tr>
    <tr>
      <td align="center">7</td>
      <td><code>%plsdonate_milestone_bar%</code></td>
      <td>A visual 10-block progress bar (filled green, empty gray).</td>
      <td><code>■■■■■■■■□□</code> (Color-coded)</td>
    </tr>
    <tr>
      <td align="center">8</td>
      <td><code>%plsdonate_player_total%</code></td>
      <td>The formatted total amount donated by the player.</td>
      <td><code>Rp50.000</code></td>
    </tr>
    <tr>
      <td align="center">9</td>
      <td><code>%plsdonate_player_rank%</code></td>
      <td>The player's leaderboard position on the server.</td>
      <td><code>#3</code> (or <code>N/A</code> if none)</td>
    </tr>
    <tr>
      <td align="center">10</td>
      <td><code>%plsdonate_top_name_&lt;rank&gt;%</code></td>
      <td>Name of the player at the specified <code>&lt;rank&gt;</code>.</td>
      <td><code>Arabella</code></td>
    </tr>
    <tr>
      <td align="center">11</td>
      <td><code>%plsdonate_top_amount_&lt;rank&gt;%</code></td>
      <td>Raw amount donated by the player at <code>&lt;rank&gt;</code>.</td>
      <td><code>150000</code></td>
    </tr>
    <tr>
      <td align="center">12</td>
      <td><code>%plsdonate_top_amount_formatted_&lt;rank&gt;%</code></td>
      <td>Formatted donation amount of the player at <code>&lt;rank&gt;</code>.</td>
      <td><code>Rp150.000</code></td>
    </tr>
    <tr>
      <td align="center">13</td>
      <td><code>%plsdonate_recent_name%</code></td>
      <td>Username of the most recent donor.</td>
      <td><code>RyanBedrock</code></td>
    </tr>
    <tr>
      <td align="center">14</td>
      <td><code>%plsdonate_recent_amount%</code></td>
      <td>Raw amount of the most recent donation.</td>
      <td><code>20000</code></td>
    </tr>
    <tr>
      <td align="center">15</td>
      <td><code>%plsdonate_recent_amount_formatted%</code></td>
      <td>Formatted amount of the most recent donation.</td>
      <td><code>Rp20.000</code></td>
    </tr>
  </tbody>
</table>

---

## 1. Milestone & Goal Placeholders
These placeholders track your server's fundraising progress. The milestone goal target and starting offset are configured in your `config.yml`.

<table>
  <thead>
    <tr>
      <th align="left">Placeholder</th>
      <th align="left">Output Description</th>
      <th align="left">Example Output</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>%plsdonate_milestone_title%</code></td>
      <td>The title of the current goal milestone.</td>
      <td><code>June Goal</code></td>
    </tr>
    <tr>
      <td><code>%plsdonate_milestone_current%</code></td>
      <td>The raw total amount donated (+ config offset).</td>
      <td><code>750000</code></td>
    </tr>
    <tr>
      <td><code>%plsdonate_milestone_current_formatted%</code></td>
      <td>The formatted total amount donated (with currency symbols).</td>
      <td><code>Rp750.000</code></td>
    </tr>
    <tr>
      <td><code>%plsdonate_milestone_target%</code></td>
      <td>The formatted target amount of the milestone.</td>
      <td><code>Rp1.000.000</code></td>
    </tr>
    <tr>
      <td><code>%plsdonate_milestone_remaining%</code></td>
      <td>The formatted amount remaining to reach the goal.</td>
      <td><code>Rp250.000</code></td>
    </tr>
    <tr>
      <td><code>%plsdonate_milestone_percent%</code></td>
      <td>The goal completion percentage (capped at 100%).</td>
      <td><code>75.0</code></td>
    </tr>
    <tr>
      <td><code>%plsdonate_milestone_bar%</code></td>
      <td>A visual 10-block progress bar (filled green, empty gray).</td>
      <td><code>■■■■■■■■□□</code> (Color-coded)</td>
    </tr>
  </tbody>
</table>

---

## 2. Personal Player Placeholders
These placeholders display personalized statistics for the player requesting them.

<table>
  <thead>
    <tr>
      <th align="left">Placeholder</th>
      <th align="left">Output Description</th>
      <th align="left">Example Output</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>%plsdonate_player_total%</code></td>
      <td>The formatted total amount donated by the player.</td>
      <td><code>Rp50.000</code></td>
    </tr>
    <tr>
      <td><code>%plsdonate_player_rank%</code></td>
      <td>The player's leaderboard position on the server.</td>
      <td><code>#3</code> (or <code>N/A</code> if none)</td>
    </tr>
  </tbody>
</table>

---

## 3. Global Leaderboard Placeholders
These placeholders are used to construct custom leaderboards in holograms or scoreboard menus. You must append the rank number (e.g. `1`, `2`, `3`) to the end of the placeholder.

<table>
  <thead>
    <tr>
      <th align="left">Placeholder</th>
      <th align="left">Output Description</th>
      <th align="left">Example Output</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>%plsdonate_top_name_&lt;rank&gt;%</code></td>
      <td>Name of the player at the specified <code>&lt;rank&gt;</code>.</td>
      <td><code>Arabella</code></td>
    </tr>
    <tr>
      <td><code>%plsdonate_top_amount_&lt;rank&gt;%</code></td>
      <td>Raw amount donated by the player at <code>&lt;rank&gt;</code>.</td>
      <td><code>150000</code></td>
    </tr>
    <tr>
      <td><code>%plsdonate_top_amount_formatted_&lt;rank&gt;%</code></td>
      <td>Formatted donation amount of the player at <code>&lt;rank&gt;</code>.</td>
      <td><code>Rp150.000</code></td>
    </tr>
  </tbody>
</table>

*Examples:*
* `%plsdonate_top_name_1%` $\rightarrow$ `Arabella`
* `%plsdonate_top_amount_formatted_1%` $\rightarrow$ `Rp150.000`

---

## 4. Recent Donation Placeholders
These placeholders show information about the single most recent successful donation recorded on the server.

<table>
  <thead>
    <tr>
      <th align="left">Placeholder</th>
      <th align="left">Output Description</th>
      <th align="left">Example Output</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>%plsdonate_recent_name%</code></td>
      <td>Username of the most recent donor.</td>
      <td><code>Arabella</code></td>
    </tr>
    <tr>
      <td><code>%plsdonate_recent_amount%</code></td>
      <td>Raw amount of the most recent donation.</td>
      <td><code>20000</code></td>
    </tr>
    <tr>
      <td><code>%plsdonate_recent_amount_formatted%</code></td>
      <td>Formatted amount of the most recent donation.</td>
      <td><code>Rp20.000</code></td>
    </tr>
  </tbody>
</table>


---

> [!TIP]
> All formatted values automatically adapt to the numbering and separation style defined by the `format.locale` setting in your `config.yml`.
> 
> **Common Locales by Format:**
> * **`id-ID`** $\rightarrow$ `1.000.000` (Indonesian dot separator)
> * **`en-US`** $\rightarrow$ `1,000,000` (US English comma separator)
> * **`fr-FR`** $\rightarrow$ `1 000 000` (French space separator)
> * **`de-CH`** $\rightarrow$ `1'000'000` (Swiss German apostrophe separator)
