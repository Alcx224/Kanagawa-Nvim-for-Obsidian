# Kanagawa Nvim

[Kanagawa Nvim](https://github.com/Alcx224/Kanagawa-Nvim-for-Obsidian) is my attempt to replicate [kanagawa.nvim](https://github.com/rebelot/kanagawa.nvim) in Obsidian.
Shout-out to [rebelot](https://github.com/rebelot) for the original Neovim theme.
Shout-out to [Takuya (craftzdog)](https://github.com/craftzdog) for the inspiration from his [Kanagawa theme for Inkdrop](https://github.com/inkdropapp/kanagawa-wave-syntax).

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/alcx224)

Enable it under **Settings → Appearance → Themes**. The theme is named Kanagawa Nvim for Obsidian.

## Variants

The three palettes come from kanagawa.nvim.

- **Wave** is the dark color scheme. It is the default.
- **Lotus** is the light color scheme. Switch it under **Settings → Appearance → Base color scheme**.
- **Dragon** is a darker alternate for dark mode. Install the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin, then set **Dark variant** to Dragon. Without that plugin, dark mode stays Wave.

## Settings

Install the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin, then open **Kanagawa Nvim for Obsidian** in its settings. Without that plugin, every option keeps its default.

| Option | Default | Choices |
| --- | --- | --- |
| **Dark variant** | Wave | Wave, Dragon |
| **Heading colors** | Color per level | Color per level, Single color |
| **Square corners** | Off | On sets every corner radius to 0px, like kanagawa.nvim. Off uses Obsidian's default corners. |

**Color per level** gives each heading its own palette color. The `#` marks match their heading.

| Level | Wave | Lotus | Dragon |
| --- | --- | --- | --- |
| h1 | carpYellow | lotusYellow3 | dragonYellow |
| h2 | surimiOrange | lotusOrange | dragonOrange |
| h3 | waveAqua2 | lotusAqua | dragonAqua |
| h4 | crystalBlue | lotusBlue4 | dragonBlue2 |
| h5 | oniViolet | lotusViolet4 | dragonViolet |
| h6 | sakuraPink | lotusPink | dragonPink |

**Single color** makes every heading the palette's yellow.

To get the 1.4.x look back, set **Heading colors** to **Single color** and turn on **Square corners**.

## Development

```bash
npm install
npm run lint
```

## Screenshot

![Kanagawa Nvim for Obsidian](./screenshots/readme.png)
