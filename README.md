# Offcanvas Extension For Quarto

This Quarto extension provides a simple way to create Bootstrap 5 offcanvas components in your HTML documents.

Offcanvas components are sliding panels that can be triggered from buttons and appear from any edge of the viewport.
A fenced div becomes the panel, its first heading becomes the title, and the trigger is written for you.

## Installation

```bash
quarto add mcanouil/quarto-offcanvas@1.4.3
```

This will install the extension under the `_extensions` subdirectory.

If you're using version control, you will want to check in this directory.

## Turning the extension off

Set `enabled: false` under `extensions.offcanvas` in the front matter of a page.
The extension then leaves that page as it is: no panel, no trigger and no stylesheet.

```yaml
extensions:
  offcanvas:
    enabled: false
```

## Documentation

The full documentation lives at <https://m.canouil.dev/quarto-offcanvas/>: every panel and trigger attribute, document-wide defaults, margin overtaking, Bootstrap's version requirements, and panels you can open.

[`example.qmd`](example.qmd) is a short, standalone starting point you can copy.

## Licence

[MIT](https://github.com/mcanouil/quarto-offcanvas?tab=MIT-1-ov-file#readme).
