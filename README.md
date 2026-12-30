# Aqua Fiesta Theme

[![Lint](https://github.com/home-assistant-community-themes/aqua-fiesta/actions/workflows/lint.yml/badge.svg?branch=master)](https://github.com/home-assistant-community-themes/aqua-fiesta/actions/workflows/lint.yml)
[![hacs_badge](https://img.shields.io/badge/HACS-Default-orange.svg)](https://github.com/hacs/integration)


> Aqua Fiesta Theme by Nicole Zeckner

An aqua theme with orange accents, designed to match the accent wall in my kitchen. The theme name comes from that paint color.

## Screenshots

### Overview

![Theme - Overview](https://raw.githubusercontent.com/home-assistant-community-themes/aqua-fiesta-theme/master/docs/theme-overview.png)

![Theme - Kitchen Dash](https://raw.githubusercontent.com/home-assistant-community-themes/aqua-fiesta-theme/master/docs/kitchen-dash.PNG)

### Map

![Theme - Map](https://raw.githubusercontent.com/home-assistant-community-themes/aqua-fiesta-theme/master/docs/theme-map.png)

### Logbook

![Theme - Logbook](https://raw.githubusercontent.com/home-assistant-community-themes/aqua-fiesta-theme/master/docs/theme-logbook.png)

### Developer Tools

![Theme - Developer Tools](https://raw.githubusercontent.com/home-assistant-community-themes/aqua-fiesta-theme/master/docs/theme-developer-tools.png)

### Configuration

![Theme - Configuration](https://raw.githubusercontent.com/home-assistant-community-themes/aqua-fiesta-theme/master/docs/theme-configuration.png)

### Profile

![Theme - Profile](https://raw.githubusercontent.com/home-assistant-community-themes/aqua-fiesta-theme/master/docs/theme-profile.png)

## Installation

Add the following code to your `configuration.yaml` file (reboot required).

```yaml
frontend:
  ... # your configuration.
  themes: !include_dir_merge_named themes
  ... # your configuration.
```

### HACS

1. Go to the Community Store.
2. Search for `Aqua Fiesta`.
3. Navigate to `Aqua Fiesta` theme.
4. Press `Install`.
6. Go to services and trigger the `frontend.reload_themes` service.

### Manual

Clone this repository in your existing (or create it) `themes/` folder.

```bash
cd themes/
git clone https://github.com/home-assistant-community-themes/aqua-fiesta.git
```

Or using submodules:

```bash
cd themes/
git submodule add https://github.com/home-assistant-community-themes/aqua-fiesta.git
```

## Development

With Docker and Compose installed, run these from this repository:

```bash
docker compose up               # Home Assistant with this theme, at http://localhost:8123
docker compose run --rm lint    # the pull request check
```

Sign in with `dev` / `dev`. Saving `themes/aqua_fiesta.yaml` updates the open page. The "Theme check" dashboard shows the common cards and controls.

Editors that support [dev containers](https://containers.dev/supporting) can open this repository in the same container.
