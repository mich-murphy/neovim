<h1>
<picture>
  <source media="(max-width: 1150px)" srcset="docs/images/header-narrow.svg">
  <img src="docs/images/header.svg" alt="Neovim configuration">
</picture>
</h1>

This is my Neovim configuration for writing Go, Lua, Nix, Python, Rust, TypeScript, and prose. It's my own setup, so use it as a reference rather than a template.

## How it works

The following diagram shows which installer owns each layer:

<picture>
  <source media="(max-width: 1150px)" srcset="docs/images/installers-narrow.svg">
  <img src="docs/images/installers.svg" alt="Nix installs Neovim, lazy.nvim installs plugins, and Mason installs editor tools. Mason's tools aren't pinned to a version.">
</picture>

**Figure 1.** Nix and lazy.nvim pin versions in a lock file, and Mason doesn't.

The following diagram shows the order in which the configuration loads:

<picture>
  <source media="(max-width: 1150px)" srcset="docs/images/startup-narrow.svg">
  <img src="docs/images/startup.svg" alt="init.lua loads options, keymaps, and autocommands, then lazy.nvim, which loads most plugins on demand.">
</picture>

**Figure 2.** Settings load first, and most plugins wait until you need them.

## Get started

Before you begin, install the following. On my machines, [nix-config](https://github.com/mich-murphy/nix-config) installs most of them.

- Neovim 0.12 or later
- Git 2.19 or later, curl, GNU tar, gzip, and unzip
- ripgrep, for `:grep`
- A C compiler
- The tree-sitter CLI 0.26.1 or later, but not from npm
- Go, Node.js with npm, and Python 3, which some editor tools need

To install the configuration, do the following:

1. If you have a configuration in `~/.config/nvim`, move it aside.
1. Clone this repository:

   ```sh
   git clone https://github.com/mich-murphy/neovim.git ~/.config/nvim
   ```

1. Start Neovim. On the first start, lazy.nvim installs itself and the plugins. The plugins then install syntax parsers and editor tools.
1. To install any editor tools that are still missing, run `:MasonToolsInstall`. To find out why a tool didn't install, run `:checkhealth mason`.

## Find a key

The leader key is <kbd>Space</kbd>. Press it and wait to see every key that can follow.

The following table lists the keys to start with:

| Key | Result |
| --- | --- |
| <kbd>Space</kbd>&nbsp;<kbd>?</kbd> | Shows the keys for this buffer |
| <kbd>Space</kbd>&nbsp;<kbd>l</kbd> | Opens lazy.nvim |
| <kbd>Space</kbd>&nbsp;<kbd>c</kbd>&nbsp;<kbd>m</kbd> | Opens Mason |

## Repository layout

The following table shows where to find the main files:

| Path | Contents |
| --- | --- |
| `init.lua` | The entry point |
| `lua/config/` | Options, keymaps, autocommands, and the lazy.nvim setup |
| `lua/plugins/` | Plugins, in one file for each concern |
| `after/lsp/` | Settings for individual language servers |
| `lazy-lock.json` | Pinned plugin versions |

## Learn more

- [Neovim documentation](https://neovim.io/doc/)
- [lazy.nvim documentation](https://lazy.folke.io/)

## Get help

To ask a question or report a problem, [open an issue](https://github.com/mich-murphy/neovim/issues).

## License

[Apache 2.0](LICENSE). The font in the diagrams uses the [SIL Open Font License](docs/images/LICENSE-Monaspace.txt).
