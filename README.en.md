# DeepSeek Harness · MD3 Monet Background

[简体中文](README.md) · English

A **DeepSeek Harness plugin** for custom wallpapers and Google Material Design 3 / Material You (Monet) colors. **Upload your own image** in **Settings → Background**, or drag a local image into the preview. Your wallpaper appears behind the sidebar, conversations, and Windows title bar.

Images are stored locally at their original resolution, including 1080p and 4K, with a 25 MB limit per image. Moving the source file or restarting DSH preserves the saved background. To restore full detail from an image saved by an older version that reduced its resolution, select the original file again.

## Material You colors

The plugin uses Google's Material Color Utilities Celebi quantization and Score ranking to select up to four representative seed colors from a small wallpaper sample. Each candidate becomes a coordinated light and dark theme through Tonal Spot / HCT. Images with fewer suitable hues offer fewer options. Grayscale images use a color from the image as their fallback.

Each scheme includes matching light and dark themes for buttons, selections, inputs, menus, text, and surfaces. Preview the color cards in **Wallpaper colors** and select a scheme to apply it immediately. Your choice is saved locally with the wallpaper.

Choose **Readability first**, **Balanced**, or **Wallpaper first** to adjust the balance between wallpaper visibility and text readability. Image processing and settings storage happen in the current client.

## Installation

Open **Plugins → Add plugin** in DSH and enter `github:banka2101/dsh-md3-monet-background#v1.3.1`, then enable the plugin. You can also download the `.tgz` bundle and enter its full local path in the same dialog. [Latest release](https://github.com/banka2101/dsh-md3-monet-background/releases/latest)

Supports the DSH `0.2.2` series starting with `0.2.2-rc.1`. Verified on **Windows desktop DSH `0.2.2-rc.5`**.

## Screenshots

### Home screen

![Dune wallpaper with warm colors](docs/screenshots/home-dunes.png)

![Grassland wallpaper with earthy colors](docs/screenshots/home-grassland.png)

![Illustration wallpaper with teal colors](docs/screenshots/home-illustration.png)

![Abstract wallpaper with blue colors](docs/screenshots/home-abstract.png)

### Background settings

![Background settings with four Material You wallpaper color candidates](docs/screenshots/background-settings.png)

*Upload your own image, then preview and select up to four Material You (Monet) color candidates extracted from it under Wallpaper colors. This example shows all four options. Each selection updates the interface with matching light and dark themes.*

### Conversations

![Conversation with a custom wallpaper](docs/screenshots/conversation.png)

*The wallpaper continues behind the conversation. Input fields and message containers use colors generated from the same image.*

Example wallpapers are from Google, kieed, and Microsoft Design.

## Agent installation

Give the repository URL to a DeepSeek Harness Agent and ask it to follow the [agent installation guide](AGENT_README.md).

[MIT](LICENSE) · [Material Color Utilities license](LICENSE-MATERIAL-COLOR-UTILITIES)
