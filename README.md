# Smaller Avatars

<p align="center"><img src="assets/penguin.gif" alt="A small penguin" width="320"></p>

- Check out [my theme](https://github.com/HinnoNguyen/HinnoDiscordTheme) (as an example)

Smaller chat avatars for Discord, done properly: the **reply line, avatar decoration and message indent shrink with the avatar**, so nothing ends up misaligned.

| Before | After |
| --- | --- |
| ![Before](assets/before.png) | ![After](assets/after.png) |

Works with [Vencord](https://vencord.dev) and [BetterDiscord](https://betterdiscord.app), on its own or alongside any other theme.

## Install

**Option 1: theme file**

1. Download [`smaller-avatars.theme.css`](smaller-avatars.theme.css).
2. Put it in your themes folder:
   - Vencord: Settings → Themes → *Open Themes Folder*
   - BetterDiscord: Settings → Themes → *Open Themes Folder*
3. Enable **Smaller Avatars** in the Themes tab.

**Option 2: one line in Quick CSS / Custom CSS**

Add this to the very top:

```css
@import url("https://cdn.jsdelivr.net/gh/HinnoNguyen/smaller-avatars@main/smaller-avatars.css");
:root { --smaller-avatars-size: 32px; }
```

## Settings

| Variable | Default | Description |
| --- | --- | --- |
| `--smaller-avatars-size` | `32px` | Chat avatar size. Discord's default is `40px`. |

Use a `rem` value to make avatars follow your text size. For example, `2.5rem` keeps Discord's own proportions at any font size, which is handy for themes that change the base text size.

## Example

My theme **[Hinno](https://github.com/HinnoNguyen/HinnoDiscordTheme)** is a full theme that uses this snippet. It's built on [system24](https://github.com/refact0r/system24) with rounded panels, the Monaspace font and smaller text. Avatars are set to `2.5rem`, so they shrink together with the text.

![Hinno theme preview](assets/hinno-preview.jpg)

*The background picture in this screenshot is art by [@kazari_tayu](https://x.com/kazari_tayu/status/1684955355540037632). It isn't included in the theme. Set `--hinno-background` to a picture URL of your own.*

## How it works

Discord calculates the whole cozy message layout (avatar, avatar decoration, reply line and message indent) from two variables: `--chat-avatar-size` and `--custom-message-avatar-size`. This snippet sets both of them, so every part stays in proportion.

Discord's own font-size slider switches to fixed avatar sizes below 16px. The snippet points those back to your setting too.

## Notes

- Only affects **cozy** message display. Compact mode doesn't show chat avatars.
- When Discord renames its CSS classes, the slider-specific part may need an update. The main part only uses variables and is unaffected. Please open an issue if something looks off.

## Credits

- Background art in the screenshots: by [kazari_tayu](https://x.com/kazari_tayu/status/1684955355540037632). The artwork is not part of this repository, and all rights belong to the artist.
- The example theme also uses [system24](https://github.com/refact0r/system24) and [midnight-discord](https://github.com/refact0r/midnight-discord) by refact0r, and the [Monaspace](https://monaspace.githubnext.com) font by GitHub Next. See [HinnoDiscordTheme](https://github.com/HinnoNguyen/HinnoDiscordTheme).

## License

[MIT](LICENSE). This covers the CSS in this repository only, not the artwork above.
