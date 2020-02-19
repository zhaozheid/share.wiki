Welcome to the share wiki!
```
// Future versions of Hyper may add additional config options,
// which will not automatically be merged into this file.
// See https://hyper.is#cfg for all currently supported options.

module.exports = {
  config: {
    // choose either `'stable'` for receiving highly polished,
    // or `'canary'` for less polished but more frequent updates
    updateChannel: "stable",

    // default font size in pixels for all tabs
    fontSize: 12,

    // font family with optional fallbacks
    fontFamily: '"Meslo LG M for Powerline"',

    // default font weight: 'normal' or 'bold'
    fontWeight: "normal",

    // font weight for bold characters: 'normal' or 'bold'
    fontWeightBold: "normal",

    // terminal cursor background color and opacity (hex, rgb, hsl, hsv, hwb or cmyk)
    cursorColor: "#000000",

    // terminal text color under BLOCK cursor
    cursorAccentColor: "#000",

    // `'BEAM'` for |, `'UNDERLINE'` for _, `'BLOCK'` for █
    cursorShape: "BLOCK",

    // set to `true` (without backticks and without quotes) for blinking cursor
    cursorBlink: true,

    // color of the text
    foregroundColor: "#d5d5d5",

    // terminal background color
    // opacity is only supported on macOS
    backgroundColor: "#3b3b3b",

    // terminal selection color
    selectionColor: "#63636300",

    // border color (window, tabs)
    borderColor: "#000",

    // custom CSS to embed in the main window
    css: "",

    // custom CSS to embed in the terminal window
    termCSS: "",

    // if you're using a Linux setup which show native menus, set to false
    // default: `true` on Linux, `true` on Windows, ignored on macOS
    showHamburgerMenu: "",

    // set to `false` (without backticks and without quotes) if you want to hide the minimize, maximize and close buttons
    // additionally, set to `'left'` if you want them on the left, like in Ubuntu
    // default: `true` (without backticks and without quotes) on Windows and Linux, ignored on macOS
    showWindowControls: "left",

    // custom padding (CSS format, i.e.: `top right bottom left`)
    padding: "10px",

    // the full list. if you're going to provide the full color palette,
    // including the 6 x 6 color cubes and the grayscale map, just provide
    // an array here instead of a color map object
    colors: {
      black: "#000000",
      red: "#f68d8c",
      green: "#a7d3a9",
      yellow: "#ffd478",
      blue: "#77aad5",
      magenta: "#d6acd5",
      cyan: "#75d4d5",
      white: "#fefefe",
      lightBlack: "#000000",
      lightRed: "#f68d8c",
      lightGreen: "#a7d3a9",
      lightYellow: "#ffd478",
      lightBlue: "#77aad5",
      lightMagenta: "#d6acd5",
      lightCyan: "#75d4d5",
      lightWhite: "#fefefe"
    },

    // the shell to run when spawning a new session (i.e. /usr/local/bin/fish)
    // if left empty, your system's login shell will be used by default
    //
    // Windows
    // - Make sure to use a full path if the binary name doesn't work
    // - Remove `--login` in shellArgs
    //
    // Bash on Windows
    // - Example: `C:\\Windows\\System32\\bash.exe`
    //
    // PowerShell on Windows
    // - Example: `C:\\WINDOWS\\System32\\WindowsPowerShell\\v1.0\\powershell.exe`
    shell: "zsh",

    // for setting shell arguments (i.e. for using interactive shellArgs: `['-i']`)
    // by default `['--login']` will be used
    shellArgs: ["--login"],

    // for environment variables
    env: {},

    // set to `false` for no bell
    bell: "SOUND",

    // if `true` (without backticks and without quotes), selected text will automatically be copied to the clipboard
    copyOnSelect: false,

    // if `true` (without backticks and without quotes), hyper will be set as the default protocol client for SSH
    defaultSSHApp: true

    // if `true` (without backticks and without quotes), on right click selected text will be copied or pasted if no
    // selection is present (`true` by default on Windows and disables the context menu feature)
    // quickEdit: true,

    // URL to custom bell
    // bellSoundURL: 'http://example.com/bell.mp3',

    // for advanced config flags please refer to https://hyper.is/#cfg
  },

  // a list of plugins to fetch and install from npm
  // format: [@org/]project[#version]
  // examples:
  //   `hyperpower`
  //   `@company/project`
  //   `project#1.0.1`
  plugins: [],

  // in development, you can create a directory under
  // `~/.hyper_plugins/local/` and include it here
  // to load it and avoid it being `npm install`ed
  localPlugins: [],

  keymaps: {
    // Example
    // 'window:devtools': 'cmd+alt+o',
  }
};

```
```
{
    "window.zoomLevel": 0,
    "editor.minimap.enabled": false,
    "typescript.updateImportsOnFileMove.enabled": "always",
    "workbench.iconTheme": "material-icon-theme",
    "editor.fontSize": 16,
    "terminal.integrated.fontFamily": "\"Meslo LG M for Powerline\"",
    "terminal.external.osxExec": "Hyper.app",
    "workbench.colorCustomizations": {
        "terminal.ansiBlack": "#000000",
        "terminal.ansiRed": "#f68d8c",
        "terminal.ansiGreen": "#a7d3a9",
        "terminal.ansiYellow": "#ffd478",
        "terminal.ansiBlue": "#77aad5",
        "terminal.ansiMagenta": "#d6acd5",
        "terminal.ansiCyan": "#75d4d5",
        "terminal.ansiWhite": "#fefefe",
        "terminal.ansiBrightBlack": "#000000",
        "terminal.ansiBrightRed": "#f68d8c",
        "terminal.ansiBrightGreen": "#a7d3a9",
        "terminal.ansiBrightYellow": "#ffd478",
        "terminal.ansiBrightBlue": "#77aad5",
        "terminal.ansiBrightMagenta": "#d6acd5",
        "terminal.ansiBrightCyan": "#75d4d5",
        "terminal.ansiBrightWhite": "#fefefe",
    },
    "[typescript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },
    "[typescriptreact]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },
    "[javascript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },
    "[json]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },
    "terminal.integrated.shell.osx": "/bin/zsh",
    "explorer.compactFolders": false
}
```