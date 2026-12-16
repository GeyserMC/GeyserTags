# GeyserTags
This directory contains the tags that the OpenCollabDiscordBot will use. `.tag` files contain the tag data, they are Discord Markdown files with a little header for settings.

## Format
All tags follow this format:
```markdown
type: embed

---

Some nice Discord Markdown message
```
See [here](https://support.discord.com/hc/en-us/articles/210298617-Markdown-Text-101-Chat-Formatting-Bold-Italic-Underline-) for information on Discord Markdown

## Type: Embed
The below lays out the `embed` tag type, allows for Markdown to be sent as an embed. It also has an optional `aliases` attribute which allows you to define aliases for a tag. Additionally, an optional attribute is `image`, which will display an image at the bottom of the embed. Finally, you can use `button` (up to 5) to specify a button, using markdown link syntax.

```markdown
type: embed
aliases: test1, test2
title: Test
color: neutral | success | failure | warning
image: https://example.com/example.png
button: [View Rory](https://example.com)
button: [Floodgate Wiki](https://wiki.geysermc.org/floodgate/)

---

Test
```

## Type: Text 
The below lays out the `text` tag type, allows for Markdown to be sent as a basic message. It also has an optional `aliases` attribute which allows you to define aliases for a tag. The `button` tag is also supported here.

```markdown
type: text

---

Test
```

## Type: Issue Only
The `issue-only` tag type is never sent as a tag, it is only used as an automatic response to an issue (see [Issue responses](#issue-responses) below). `aliases` and `image` are ignored for this type, and `issues` is required.

```markdown
type: issue-only
issues: Connection timed out

---

The Geyser instance cannot connect to your Java server.
```

## Issue responses
Any tag can list `issues`, text that the bot looks for in logs, dumps, pasted errors and screenshots (read with OCR). When one is found, the bot replies with the tag content as a fix. Separate multiple triggers with `||`.

- `title` is used as the heading of the response, it defaults to the first trigger if not set.
- Matching ignores case and quotes (`"`, `'` and the curly quotes OCR sometimes produces).
- A trigger ending in a number only matches that whole number, so `code-1` does not match `code-13`.

```markdown
type: embed
hidden: true
issues: InitialConnection-1||Connection-1
title: "NetherNet" error code
color: failure

---

The client cannot connect to the server because it has no internet connection.
```

## Hidden tags
Add `hidden: true` to any tag to leave it out of the `/tags` list and tag autocomplete. It can still be used by name, and still works as an issue response. This is useful for tags that only exist as issue responses, such as the error code tags in `disconnect`.
