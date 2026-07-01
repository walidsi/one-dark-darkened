# One Dark Darkened (VS Code port)

A VS Code color theme ported from [pavles6/one-dark-darkened](https://github.com/pavles6/one-dark-darkened),
a darkened, higher-contrast variant of One Dark originally made for [Zed](https://zed.dev).

This is an unofficial port: colors were mapped by hand from the Zed theme's `style` and `syntax`
sections to VS Code's `colors` and `tokenColors` schema, since the two editors use different
theming formats.

## Install (quick, no packaging)

1. Copy `themes/one-dark-darkened-color-theme.json` into your VS Code themes folder, or
2. Open this folder in VS Code and press `F5` to launch an Extension Development Host with the
   theme pre-loaded, or
3. Package it as a real extension (see below) and install the `.vsix`.

## Package as an installable extension

```bash
npm install -g @vscode/vsce
vsce package
```

This produces a `.vsix` file. Install it with:

```bash
code --install-extension one-dark-darkened-1.0.0.vsix
```

Or via the Extensions view in VS Code: `...` menu → **Install from VSIX...**

Then select **One Dark Darkened** from the theme picker (`Ctrl+K Ctrl+T` / `Cmd+K Cmd+T`).

## Notes

- Original theme and colors: [pavles6](https://github.com/pavles6/one-dark-darkened) (MIT licensed).
- If you spot a scope that doesn't look right for a particular language, `editor.tokenColorCustomizations`
  in your `settings.json` is the fastest way to tweak it without editing this file.
