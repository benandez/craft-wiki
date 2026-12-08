---
title: Default formatting for new documents
description: Make new WordCraft documents start with your own font, styles and theme, and reset them.
parent: workflows
sidebar:
  order: 1
---

Every new blank document in WordCraft starts from the **Normal template**. Out of the box it uses WordCraft's built-in formatting. Change it once with **Set As Default** and every new blank document after that starts with your font, styles and theme, including after you restart WordCraft.

Documents you open are never changed. A `.docx`, `.doc`, `.rtf` or `.odt` file keeps its own formatting.

## Set your default font

1. Open the **Font** dialog: on the **Home** tab, click the small arrow in the corner of the **Font** group.
2. Choose the font, size and other settings you want.
3. Click **Set As Default**.
4. Choose **All documents based on the Normal template?** and click **OK**.

If you choose **This document only?** instead, the formatting applies to the open document and the template stays as it was. Click **Cancel** to go back to the Font dialog with your changes still in it.

## Make a changed style the default

To change one style, such as **Normal** or **Heading 1**, for all new documents:

1. Right-click the style in the **Styles** gallery on the **Home** tab, or in the **Styles** pane, and choose **Modify…**.
2. Make your changes.
3. Tick **New documents based on this template**, then click **OK**.

The open document and the template change together, as one step you can undo in the document.

## Make a style set and theme the default

1. On the **Design** tab, pick a theme, style set and paragraph spacing.
2. In the **Document Formatting** group, click **Set as Default**.
3. Click **OK** to use the current style set and theme for all new documents.

## Go back to WordCraft's built-in formatting

Choose **File › Options › Advanced** and, under **Default formatting**, click **Reset…**. New documents then use WordCraft's built-in formatting again. Your saved defaults can't be recovered, so WordCraft asks before it resets them.

## Where the template is kept

The template is a Word template file called `Normal.dotx` in WordCraft's settings folder:

| System | Folder |
|---|---|
| Windows | `%APPDATA%\WordCraft` |
| macOS | `~/Library/Application Support/WordCraft` |
| Linux and BSD | `~/.config/wordcraft` |

In the web version, the template is saved in your browser's storage for the site. Clearing the site's data removes it.

If the file is damaged, new documents use the built-in formatting and WordCraft shows a message. The next **Set As Default** replaces the damaged file. If WordCraft can't read the file at all, for example because of its permissions, **Set As Default** stops with a message and leaves the file as it is, so your saved defaults aren't lost.

The template keeps WordCraft's built-in styles as they were when you first saved it. Styles added or changed in later WordCraft updates don't reach your new documents until you reset the template.

## Not available yet

The **Paragraph** and **Page Setup** dialogs don't have a **Set As Default** button yet. AI assistants and scripts can already set those defaults with the `para.setDefault` and `layout.setDefault` commands. See [AI agents](/apps/wordcraft/ai-agents/).

## For AI assistants and scripts

| Command | What it does |
|---|---|
| `format.setDefault` | Font defaults (Font › Set As Default). |
| `para.setDefault` | Paragraph defaults. |
| `layout.setDefault` | Page setup defaults. |
| `styles.setDefault` | Saves a style into the template. |
| `design.setDefault` | Saves the style set, theme and paragraph spacing. |
| `defaults.reset` | Resets the template to the built-in formatting. |

Pass `"scope": "new"` to save to the template, or `"scope": "document"` to change only the open document. An assistant connected to the running app can change the template. A headless session (`wordcraft-cli mcp --headless`) can't.
