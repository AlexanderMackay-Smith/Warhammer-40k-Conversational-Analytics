# Warhammer 40K Servitor Agent :gear: :skull:

A Snowflake agent that answers questions about Warhammer 40,000 stats in plain English, and replies in the voice of a servitor.

![Status](https://img.shields.io/badge/status-in%20progress-yellow.svg) [![GitHub Issues](https://img.shields.io/github/issues/AlexanderMackay-Smith/Warhammer-40k-Conversational-Analytics.svg)](https://github.com/AlexanderMackay-Smith/Warhammer-40k-Conversational-Analytics/issues) [![GitHub Pull Requests](https://img.shields.io/github/issues-pr/AlexanderMackay-Smith/Warhammer-40k-Conversational-Analytics.svg)](https://github.com/YOUR-AlexanderMackay-Smith/Warhammer-40k-Conversational-Analytics/pulls)

<br>

<table border="0">
 <tr>
    <td><b>:rocket: PROJECT</b></td>
    <td><b>:link: LINK</b></td>
 </tr>
 <tr>
    <td>Semantic view <br>Data cleaning</td>
    <td><a href="semantic_view/40k_stats.sv.yaml">Snowflake YAML</a> <br><a href="alteryx/40k_data_cleaning.yxmd">Alteryx workflow</a></td>
 </tr>
 <tr>
    <td><b>:hammer_and_wrench: TOOLS</b></td>
    <td><b>:oil_drum: DATA</b></td>
 </tr>
 <tr>
    <td>Alteryx, <br>Snowflake, <br>Cortex Analyst, <br>Claude</td>
    <td>Warhammer 40K unit, weapon, <br>ability and keyword data <br>from <a href="https://github.com/BSData/wh40k-10e">BSData</a> (10th Edition)</td>
 </tr>
</table>

### :book: About

Warhammer 40K stats are spread over hundreds of units, each with its own weapons, abilities and keywords. Comparing them by hand is slow, and comparing them in SQL means knowing how all the tables fit together.

This project puts a **semantic view** over the data, so you can ask a question in plain English and Cortex Analyst writes the SQL. An **agent** sits on top and gives the answer as a servitor, the half-machine servants of the Imperium.

```mermaid
flowchart LR
    A[BSData XML files] --> B[Raw CSVs]
    B --> C[Alteryx cleaning]
    C --> D[Snowflake tables]
    D --> E[Semantic view]
    E --> F[Servitor agent]
```

### :speech_balloon: Example Questions

- Which Space Marine weapon has the highest average damage output?
- Which Melta weapon has the highest strength?
- Which units under 100 points have a 4+ invulnerable save or better?
- Which units with the Fly keyword have the highest toughness?
- What does Turbo Boost do?

An example of the servitor's voice:

> **User:** What does Turbo Boost do?
>
> **Servitor:** *Query received. Accessing data-vault.* Ability located: TURBO BOOST. Unit makes no Advance roll. Move characteristic increased by 6 inches until phase ends. *Query complete. This unit awaits further instruction.*

# :hammer: Building the Agent

### :page_facing_up: Parsing the XML

The data comes from [BSData's Warhammer 40,000 10th Edition repository](https://github.com/BSData/wh40k-10e), a community-maintained set of data files for army-building apps such as BattleScribe. The files are XML, with one catalogue for most factions.

Claude parsed it into four raw CSV files: units, weapons, abilities and keywords.

The next step is to rebuild this stage in Alteryx and compare the two sets of results, to check the parsing is accurate.

### :broom: Data Cleaning

The [Alteryx workflow](alteryx/40k_data_cleaning.yxmd) cleans the raw files and saves one CSV for each Snowflake table:

| Output file | Snowflake table | Main cleaning steps |
|---|---|---|
| `units.csv` | `UNITS` | Splits the faction into allegiance, faction and chapter, and turns stats such as `6"` and `3+` into numbers |
| `weapons_table.csv` | `WEAPONS` | Removes duplicates, adds a weapon ID and works out attack and damage ranges |
| `weapons_keywords.csv` | `WEAPON_KEYWORDS` | Splits the keyword list into one row per keyword |
| `abilities.csv` | `ABILITIES` | Removes duplicates and renames columns |
| `keywords.csv` | `KEYWORDS` | Removes duplicates and renames columns |

Many weapons roll dice for their attacks or damage, which can't be compared as text. The workflow converts each one into a minimum, maximum and average:

| Value | Min | Max | Average |
|---|---|---|---|
| `3` | 3 | 3 | 3.0 |
| `D6+1` | 2 | 7 | 4.5 |
| `2D6` | 2 | 12 | 7.0 |

### :brain: Semantic View

The [semantic view](semantic_view/40k_stats.sv.yaml) describes each table and column, and tells Cortex Analyst how they join:

```mermaid
erDiagram
    UNITS ||--o{ WEAPONS : "UNIT_ID"
    UNITS ||--o{ ABILITIES : "UNIT_ID"
    UNITS ||--o{ KEYWORDS : "UNIT_ID"
    WEAPONS ||--o{ WEAPON_KEYWORDS : "WEAPON_ID"
```

Ability rules are long, so the view tells Cortex Analyst to return them **only when a user names a specific ability**. This stops the agent spending tokens on rules text it doesn't need.

### :mag: From Question to SQL

"Which Space Marine weapon has the highest average damage output?" becomes:

```sql
SELECT DISTINCT
    w.UNIT_NAME,
    w.WEAPON,
    w.ATTACKS,
    w.DAMAGE,
    w.ATTACKS_AVG * w.DAMAGE_AVG AS AVG_DAMAGE_OUTPUT
FROM TIL_PLAYGROUND.WH40K.WEAPONS w
JOIN TIL_PLAYGROUND.WH40K.KEYWORDS k
    ON k.UNIT_ID = w.UNIT_ID
WHERE k.KEYWORD = 'Faction: Adeptus Astartes'
ORDER BY AVG_DAMAGE_OUTPUT DESC NULLS LAST
LIMIT 10;
```

This is average attacks multiplied by average damage, before any hit, wound or save rolls.

# :gear: Running it Yourself

You need Alteryx Designer and a Snowflake account with Cortex Analyst.

1. Open the Alteryx workflow, point the input and output tools at your own folders, enable the containers and run it.
2. Load each output CSV into the matching Snowflake table listed above.
3. In the YAML, change `TIL_PLAYGROUND` and `WH40K` to your own database and schema.
4. Create the semantic view from the YAML:

```sql
CALL SYSTEM$CREATE_SEMANTIC_VIEW_FROM_YAML(
    'YOUR_DATABASE.YOUR_SCHEMA',
    $$
    -- paste the YAML here, replacing this line
    $$
);
```

5. Create an agent in Snowflake and add the semantic view as a Cortex Analyst tool.

### :world_map: Roadmap

- [x] Clean the data in Alteryx
- [x] Build the semantic view
- [ ] Parse the XML in Alteryx and check it against the current data
- [ ] Add verified queries for common questions
- [ ] Add skill files for the agent, including the servitor's voice

### :warning: Known Limitations

- The XML parsing hasn't been independently checked yet
- Ability text is cut off at 254 characters
- Weapon IDs are based on the weapon's name, so units with the same weapon share an ID and one set of keywords
- The agent can explain a named ability, but can't search for abilities by what they do
- Stats are a snapshot from July 2023, early in 10th Edition, so they don't include later points or rules updates

---

This is an unofficial fan project, not affiliated with or endorsed by Games Workshop, BSData or BattleScribe. Warhammer 40,000 and its associated names are the property of Games Workshop Limited.

Alexander Mackay-Smith, December 2026<br>
[LinkedIn][LinkedIn] :necktie:&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;[GitHub][GitHub] :octocat:&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;[Tableau Public][Tableau] :bar_chart:

[LinkedIn]: https://www.linkedin.com/in/YOUR-LINKEDIN/
[GitHub]: https://github.com/YOUR-USERNAME
[Tableau]: https://public.tableau.com/app/profile/YOUR-TABLEAU
