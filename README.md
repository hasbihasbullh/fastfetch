<h1 align="center">
  <br>
  <a href="https://github.com/hasbihasbullh/fastfetch"><img src="assets/ascii-art-text.png" alt="fastfetch" width="800"></a>
</h1>

<h4 align="center">Curated <a href="https://github.com/fastfetch-cli/fastfetch"> Fastfetch </a> configs for a sleek and informative Linux terminal.</h4>

<p align="center">
  <a href="#how-to-use">How To Use</a> •
  <a href="#available-presets">Available Presets</a> •
  <a href="#license">License</a>
</p>

## How To Use

### 1. Install Fastfetch (if not already installed)

Fastfetch is available on most major distributions. Here are some quick installation methods:

- **Arch Linux / Manjaro**:

  ```bash
  sudo pacman -S fastfetch
  ```
- **Debian / Ubuntu**:
  ```bash
  sudo apt install fastfetch
  ```
- **Fedora**:
  ```bash
  sudo dnf install fastfetch
  ```
- Or build from source (see the official repository for instructions).

### 2. Use These Presets

There are two simple ways to use the provided configurations:

**Method 1: Set as your default config (recommended)**

```bash
# Choose one of the presets, for example minimal.jsonc
cp minimal.jsonc ~/.config/fastfetch/config.jsonc

# Or use one of the others
cp default.jsonc ~/.config/fastfetch/config.jsonc
cp full-info.jsonc ~/.config/fastfetch/config.jsonc
```

After this, simply run:

```bash
fastfetch
```

**Method 2: Run temporarily without changing your default config**

```bash
fastfetch -c minimal.jsonc
# or
fastfetch -c default.jsonc
# or
fastfetch -c full-info.jsonc
```

The `~/.config/fastfetch/` directory will be created automatically if it doesn't exist.

## Available Presets

- `minimal.jsonc`

  Extremely lightweight and clean. No logo, only essential information (OS, Kernel, Host, Terminal, Uptime, Memory). Perfect for minimalists.

- `default.jsonc`

  Balanced and similar to Fastfetch's default look but more refined. Displays standard info like OS, hardware, desktop environment/window manager, and ends with a color palette.

- `full-info.jsonc`

  Shows nearly everything Fastfetch can detect — including hardware temperatures, detailed network info, weather, Bluetooth devices, and much more. Great for debugging or showing off complete system specs.

## License

MIT

---

> [hasbihasbullh.my.id](https://www.hasbihasbullh.my.id) &nbsp;&middot;&nbsp;
> GitHub [@hasbihasbullh](https://github.com/hasbihasbullh) &nbsp;&middot;&nbsp;
> Instagram [@hasbihasbullh\_](https://instagram.com/hasbihasbullh_)
