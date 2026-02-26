## Basic Operations

The editor supports two modes and various file operations.

![Basic Operations](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/basic-ops.png)

Switch modes using the toggle button group on the right side of the toolbar.

| Icon | Mode | Description |
| :--: | ---- | ----------- |
| ![WYSIWYG](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/wysiwyg.png) | WYSIWYG mode | Edit with rich-text formatting and real-time preview. |
| ![Source](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/source.png) | Source mode | Edit raw Markdown directly. The Image, Horizontal Rule, Table, Code Block, and Diagram insert buttons are also available, inserting the corresponding Markdown syntax at the end of the text. |

Switch between Normal Mode and Compare Mode using the toggle button group on the right side of the toolbar.

| Icon | Mode | Description |
| :--: | ---- | ----------- |
| ![Normal](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/normal-mode.png) | Normal Mode | Standard editing mode. |
| ![Compare](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/compare-mode.png) | Compare Mode | The editor splits into two panes with differences highlighted. The secondary (right) pane accepts direct text input or Markdown file upload. |

### File Operations

File operations are available from the toolbar.

| Icon | Action | Description |
| :--: | ------ | ----------- |
| ![New](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/create-new.png) | New | Clear the current content and create a new document. |
| ![Copy](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/copy.png) | Copy | Copy the entire document to the clipboard. |
| ![Import](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/upload.png) | Import | Load a Markdown file (.md). |
| ![Download](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/download.png) | Download | Download the document as a Markdown file (.md). |

| Icon | Action | Description |
| :--: | ------ | ----------- |
| ![Outline](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/outline.png) | Outline Toggle | Toggle the outline panel visibility from the toolbar. |

### Other

- More menu: Access Help Page, Editor Settings, and Version Info from the "⋮" button at the right end of the toolbar.
- Auto-save: Content is automatically saved to your browser's local storage.

## Text Decoration

Select text to show the bubble menu for applying formatting. Keyboard shortcuts are also available.

| Icon | Decoration | Shortcut | Description |
| :--: | ---------- | -------- | ----------- |
| ![Bold](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/bold.png) | Bold | Ctrl+B | Make selected text **bold**. |
| ![Italic](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/italic.png) | Italic | Ctrl+I | Make selected text *italic*. |
| ![Underline](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/underline.png) | Underline | Ctrl+U | Add underline to selected text. |
| ![Strikethrough](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/strikethrough.png) | Strikethrough | Ctrl+Shift+X | Add ~~strikethrough~~ to selected text. |
| ![Highlight](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/highlight.png) | Highlight | Ctrl+Shift+H | Highlight selected text. |
| ![Inline Code](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/inline-code.png) | Inline Code | Ctrl+E | Display selected text as `code`. |
| ![Link](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/link.png) | Link | Ctrl+K | Add a link to selected text. |

## Block Elements

Insert block-level elements via the toolbar or keyboard shortcuts.

| Icon | Element | Shortcut | Description |
| :--: | ------- | -------- | ----------- |
| ![Image](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/image.png) | Image | Ctrl+Alt+I | Insert an image by specifying a URL. |
| ![Horizontal Rule](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/horizontal-rule.png) | Horizontal Rule | Ctrl+Alt+R | Insert a divider line. |
| ![Table](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/table.png) | Table | Ctrl+Alt+T | Insert a 3×3 table. |
| ![Code Block](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/code-block.png) | Code Block | Ctrl+Alt+C | Insert a fenced code block with syntax highlighting. |
| ![Diagram](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/diagram.png) | Diagram | Ctrl+Alt+D | Insert a Mermaid or PlantUML diagram. |
| ![Template](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/template.png) | Template | Ctrl+Alt+P | Insert a predefined template. |

### Table

Insert and edit tables using the toolbar and in-table controls.

![Table](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/table.png)

Floating table toolbar:

| Icon | Action | Description |
| :--: | ------ | ----------- |
| ![Add Column](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/add-column.png) | Add Column | Add a new column to the right of the current column. |
| ![Remove Column](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/remove-column.png) | Remove Column | Delete the current column. |
| ![Add Row](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/add-row.png) | Add Row | Add a new row below the current row. |
| ![Remove Row](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/remove-row.png) | Remove Row | Delete the current row. |
| ![Align Left](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/align-left.png) | Align Left | Align cell text to the left. |
| ![Align Center](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/align-center.png) | Align Center | Center cell text. |
| ![Align Right](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/align-right.png) | Align Right | Align cell text to the right. |
| ![Move Row Up](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/move-row-up.png) | Move Row Up | Move the current row up. |
| ![Move Row Down](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/move-row-down.png) | Move Row Down | Move the current row down. |
| ![Move Col Left](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/move-col-left.png) | Move Col Left | Move the current column to the left. |
| ![Move Col Right](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/move-col-right.png) | Move Col Right | Move the current column to the right. |
| ![Fullscreen](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/fullscreen.png) | Fullscreen | Edit the table in fullscreen mode. |

- Navigate cells with Tab (next cell) and Shift+Tab (previous cell).

### Diagrams (Mermaid)

Create diagrams using Mermaid syntax in a code block.

![Diagrams - Mermaid](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/mermaid.png)

- Supported diagram types: Flowchart, Sequence, Class, ER, State Machine, Gantt, Mindmap, Git Graph, and more.

Floating toolbar:

| Icon | Action | Description |
| :--: | ------ | ----------- |
| ![Fold](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/fold.png) | Fold/Unfold | Collapse or expand the diagram view. |
| ![Fullscreen](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/fullscreen.png) | Fullscreen | View and edit the diagram in fullscreen mode. |
| ![Code Toggle](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/code-toggle.png) | Code Show/Hide | Toggle the code editor pane visibility. |
| ![Zoom Out](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/zoom-out.png) | Zoom Out | Zoom out the diagram. |
| ![Zoom In](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/zoom-in.png) | Zoom In | Zoom in the diagram. |
| ![Zoom Reset](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/zoom-reset.png) | Zoom Reset | Reset zoom and pan to the initial state. |

### Diagrams (PlantUML)

Create diagrams using PlantUML syntax in a code block.

![Diagrams - PlantUML](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/plantuml.png)

- Supported diagram types: Sequence, Class, Use Case, Activity, State, Component, Deployment, ER, and more.
- PlantUML diagrams are rendered via an external server (plantuml.com). You will be asked for consent before sending diagram code.

The floating toolbar provides the same icons and actions as Mermaid, plus predefined sample insertion and element helpers for arrows, participants, classes, etc.

### Images

Insert images and import Markdown files by various methods.

- Insert an image by specifying a URL via the toolbar button.
- Drag and drop image files directly into the editor.
- Paste images from the clipboard (Ctrl+V / Cmd+V).
- Drag and drop a .md file into the editor to import its content.

## Search & Replace

Find and replace text within the editor.

![Search & Replace](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/search-replace.png)

- Open the search bar from the toolbar or with the keyboard shortcut (Ctrl+F).
- Open the replace bar with Ctrl+H.

| Icon | Option | Description |
| :--: | ------ | ----------- |
| ![Match Case](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/match-case.png) | Match Case | Search with case sensitivity. |
| ![Match Word](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/match-word.png) | Match Whole Word | Search for exact word matches only. |
| ![Regex](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/regex.png) | Regular Expression | Search using a regex pattern. |

- Search also works within fullscreen code editor and table views.

## Compare & Merge

Compare and merge two documents side by side.

- Switch between Normal Mode and Compare Mode using the toggle button group on the right side of the toolbar.
- In Compare Mode, the editor splits into two panes with differences highlighted.
- The secondary (right) pane accepts direct text input or Markdown file upload.
- You can merge differences from one side to the other.

## Outline

View the document structure and navigate between sections.

![Outline Panel](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/outline.png)

| Icon | Action | Description |
| :--: | ------ | ----------- |
| ![Outline](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/icons/outline.png) | Outline Toggle | Toggle the outline panel visibility from the toolbar. |

- Click a heading in the outline to jump to that position in the editor.
- Fold/unfold sections to collapse or expand content under headings.
- Reorder sections by drag-and-drop or up/down move buttons.
- Drag the panel border to resize the outline panel width.

## Editor Settings

Customize the editor appearance and behavior.

![Editor Settings](https://raw.githubusercontent.com/kiyotaka-ueda/anytime-markdown/develop/packages/web-app/public/help/settings.png)

- Adjustable settings: Line Height, Font Size, Table Width, Editor Min Width, Editor Background Color.

