# Jot

A small, personal notepad in one HTML file. Start a quick note, arrange text and screenshots on a canvas, then save it into a project folder.

**[Try it in your browser →](https://airokz.github.io/Jot/)** · [Download index.html](https://github.com/airokz/Jot/raw/refs/heads/main/index.html)

![Jot editing a fictional billing review with Finder projects in the sidebar, rich-text cards, a connector, and an annotated screenshot on the canvas](docs/screenshot.png)

## Use it

Open the [live demo](https://airokz.github.io/Jot/) in desktop Chrome. For offline use, download [index.html](https://github.com/airokz/Jot/raw/refs/heads/main/index.html), open it in Chrome, and bookmark it with Cmd+D. The HTML file is the whole application.

- Click **Quick note** to start writing. Press **Save** and choose a Finder folder. Jot writes an HTML file and moves the note under **Projects**. Later saves update that file.
- Open a Finder folder under **Projects** to see its HTML files. Use the plus button beside the folder to start a note there.
- Double-click the canvas or click **Text** to add a rich-text block. Drag blocks by their top bars and resize them from the bottom-right handle.
- Paste or drop a PNG, JPEG, WebP, or GIF, or click **Image**. Drag the screenshot anywhere on the canvas. Resizing keeps its proportions.
- Drag empty space to pan. Use the zoom controls or click **Fit** to see the whole canvas.

### Mark up screenshots

Click **Annotate** to draw with a pen, an arrow, or a box. Choose **Select** to recolor or delete an existing mark. Markup moves and scales with the screenshot, and you can edit it again after reopening the note in Jot.

![Jot's annotation editor with a pen stroke, a red box around an example billing email, and a purple arrow](docs/annotation.png)

### Make a mind map

Add text blocks anywhere on the canvas. Click **Connect**, then click a starting block and a destination. The arrow follows both blocks when you move them. Click the arrow in Connect mode to remove it.

![A fictional billing release mind map with an overview card and four connected tasks](docs/mind-map.png)

## Shortcuts

| Key | Action |
| --- | --- |
| Cmd/Ctrl+Shift+Y | New Quick Note |
| Cmd/Ctrl+K | Find a note by title or filename |
| Cmd/Ctrl+S | Save the current note |
| Cmd/Ctrl+V | Paste text or a screenshot |
| Space + drag | Pan when the canvas has focus |
| Cmd/Ctrl + scroll | Zoom around the pointer |
| Esc | Exit Connect mode or close a dialog |
| Cmd/Ctrl+Z | Undo a change inside a text block or the annotation editor |

## Your files and privacy

Drafts are kept in this browser profile until you save them into a folder. Chrome may ask you to reconnect a folder after restarting. **Download HTML** makes a separate copy of the current note.

Each saved HTML file contains the canvas layout, rich text, screenshots, and markup. You can open the file directly in a browser to read it, or open its folder in Jot to keep editing. Other HTML files open as a read-only preview and can be copied into Quick Notes.

Jot has no analytics, accounts, remote assets, or backend. Your notes stay in browser storage and the folders you choose. A shared HTML note includes the full screenshots. The screenshots in this README use fictional data.

## Browser support and development

Use desktop Chrome for Finder folder access. The browser may restrict access to broad locations such as the Desktop root. Select a dedicated subfolder if Chrome declines access.

Edit `index.html` and reload it. Keep the application self-contained. The README and its screenshots are only needed for the repository.

GitHub Actions publishes the same `index.html` to [GitHub Pages](https://airokz.github.io/Jot/) when the app or deployment workflow changes on `main`.

## License

[Apache License 2.0](LICENSE), included in the standalone HTML. The fictional Orbit billing screenshot is adapted from [Screensho](https://github.com/airokz/Screensho) and uses the same license.
