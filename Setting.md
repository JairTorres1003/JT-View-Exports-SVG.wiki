This setting allows the extension to suggest icon files available in the workspace and user space when accessed through the command palette.

<img width="1440" alt="Captura de pantalla 2024-06-23 a la(s) 10 20 03 a m" src="https://github.com/JairTorres1003/JT-View-Exports-SVG/assets/83931760/bc461e6f-3d8e-4990-bc38-e387737d2550">

## Workspace Configuration

In the workspace settings, the configuration uses relative paths. Here is an example of how to configure the JT-View-Exports-SVG.assetsPath in the workspace settings:

```json
// .vscode/settings.json
{
  "JT-View-Exports-SVG.assetsPath": ["webview-ui/src/icons/index.tsx"]
}
```

## User Configuration

In the user settings, the configuration uses absolute paths. Here is an example of how to configure the JT-View-Exports-SVG.assetsPath in the user settings:

```json
{
  "JT-View-Exports-SVG.assetsPath": [
    "/Users/jairalexandretorrescaviedes/Documents/ICONOS/App/assets/v1/configuration.js",
    "/Users/jairalexandretorrescaviedes/Documents/ICONOS/App/assets/v1/descriptive.js",
    "/Users/jairalexandretorrescaviedes/Documents/ICONOS/App/assets/v1/functionalities.js",
    "/Users/jairalexandretorrescaviedes/Documents/ICONOS/App/assets/v1/gym.js",
    "/Users/jairalexandretorrescaviedes/Documents/ICONOS/App/assets/v1/iconography.js",
    "/Users/jairalexandretorrescaviedes/Documents/ICONOS/App/assets/v1/navigation.js",
    "/Users/jairalexandretorrescaviedes/Documents/ICONOS/App/assets/v1/socialNetworks.js",
    "/Users/jairalexandretorrescaviedes/Documents/ICONOS/App/assets/v1/specials.js"
  ]
}
```

## Manual Configuration

Both configurations can be manually edited to add new paths. As new icons are successfully extracted from files, the paths of these files will be added to the configuration automatically, ensuring that the list of available icons is always up to date.

By using these configurations, users can efficiently manage and access their icon assets within their projects and personal systems.
