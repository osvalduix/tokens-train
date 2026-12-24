# Tokens Train · Changelog

**English** · [Русский](./CHANGELOG.ru.md)

Highlights from the Tokens Train Figma plugin and Tokens Train Local (TTL) for Windows. [Download TTL](https://github.com/osvalduix/tokens-train/releases/latest/download/Tokens-Train-Local.exe) · [All app releases](https://github.com/osvalduix/tokens-train/releases)

## Plugin v0.8.3–0.8.4 · CSS export and manual import

- Generate `tokens.css` from local Figma colors and numbers while preserving token references and light and dark theme values.
- Open a CSS copy in **Local file** without GitHub or TTL. Apply selected values to Figma or download a separate updated file. The original stays untouched.

## Plugin and TTL v0.8.0–0.8.2 · Access controls and localization

- In 0.8.2, **Disconnect** revokes the pairing key and disables writes in the running app. If TTL is unavailable, the plugin warns that revocation is unconfirmed.
- TTL clears the copied pairing code after use or after 60 seconds if the clipboard has not changed.
- If you exceed 4,096 local edits in one write, the plugin keeps your selections so you can reduce the batch and retry.
- Both the plugin and the Windows app support English and Russian.

## v0.7 · Live comparison and TTL updates

- The **Local file** tab tracks edits in Figma and saved CSS. Only the changed token loses its previous selection. Writing still requires confirmation.
- The plugin checks GitHub for new TTL releases and offers to download updates.

## v0.6 · Windows app and value validation

- The Windows app replaced the command file. A single-use code pairs the plugin with one selected CSS file. Writes require permission each time the app starts.
- For invalid colors, numbers and references, the plugin identifies the CSS line and blocks the import of invalid values into Figma. You can restore supported values from Figma.
- In 0.6.4, Flow · CSS Sync and Flow Companion became Tokens Train and Tokens Train Local. Existing settings and pairings carried over.

## v0.4–0.5 · Local files

- Two-way sync came to local CSS, with separate comparison histories for GitHub and local files.
- The plugin started detecting saved edits from code editors. Local writes gained a manual confirmation step.
- Version 0.5 introduced working with a CSS copy without a local server.

## v0.3.0 · Per-token direction

The plugin groups changes by source and flags conflicts. In one review you can send some values to CSS, bring others into Figma and skip the rest.
