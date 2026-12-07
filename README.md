<div align="center">
  <img src="https://i.imgur.com/gOZy3Jf.png" width="200" height="200"/>
</div>
<h1 align="center">DFreds Effects Panel</h1>

<h4 align="center">
  <a href="https://foundryvtt.com/packages/dfreds-effects-panel">Install</a>
  ·
  <a href="https://discord.gg/Wq8AEV9bWb">Discord</a>
  ·
  <a href="https://dfreds-modules.com">Other Modules</a>
</h4>

<p align="center">
    <a href="https://github.com/DFreds/dfreds-effects-panel/pulse"><img src="https://img.shields.io/github/last-commit/DFreds/dfreds-effects-panel?style=for-the-badge&logo=github&color=7dc4e4&logoColor=D9E0EE&labelColor=302D41"/></a>
    <a href="https://github.com/DFreds/dfreds-effects-panel/releases/latest"><img src="https://img.shields.io/github/v/release/DFreds/dfreds-effects-panel?style=for-the-badge&logo=gitbook&color=8bd5ca&logoColor=D9E0EE&labelColor=302D41"/></a>
    <a href="https://github.com/DFreds/dfreds-effects-panel/stargazers"><img src="https://img.shields.io/github/stars/DFreds/dfreds-effects-panel?style=for-the-badge&logo=apachespark&color=eed49f&logoColor=D9E0EE&labelColor=302D41"/></a>
    <br/>
    <br/>
    <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgithub.com%2FDFreds%2Fdfreds-effects-panel%2Freleases%2Flatest%2Fdownload%2Fmodule.json&query=%24.compatibility.verified&style=for-the-badge&logo=foundryvirtualtabletop&label=Foundry%20Version&color=%23fe6a1f"/>
    <a href="https://forge-vtt.com/bazaar#package=dfreds-effects-panel"><img src="https://img.shields.io/badge/dynamic/json?label=Forge%20Installs&query=package.installs&suffix=%25&url=https://forge-vtt.com/api/bazaar/package/dfreds-effects-panel&colorB=68a74f&style=for-the-badge&logo=condaforge"/></a>
    <br/>
    <img src="https://img.shields.io/github/downloads/DFreds/dfreds-effects-panel/latest/dfreds-effects-panel.zip?color=2b82fc&label=LATEST%20DOWNLOADS&style=for-the-badge">
    <img src="https://img.shields.io/github/downloads/DFreds/dfreds-effects-panel/total?color=2b82fc&label=TOTAL%20DOWNLOADS&style=for-the-badge">
    <br/>
    <br/>
    <a href="https://www.patreon.com/dfreds"><img src="https://img.shields.io/badge/-Patreon-%23f96854?style=for-the-badge&logo=patreon"/></a>
    <a href="https://www.buymeacoffee.com/dfreds"><img src="https://img.shields.io/badge/-Buy%20Me%20A%20Coffee-%23ff813f?style=for-the-badge&logo=buymeacoffee"/></a>
    <br/>
    <br/>
    <a href="https://discord.gg/Wq8AEV9bWb"><img src="https://img.shields.io/discord/1200171647022403664?style=for-the-badge&logo=discord&label=Discord&labelColor=%231c1e1f&color=%235865f2&link=https%3A%2F%2Fdiscord.gg%2FWq8AEV9bWb"/></a>
</p>

<p align="center">
    <b>DFreds Effects Panel</b> is a FoundryVTT module that adds a panel of active effects for the selected token.
</p>

## Overview

The Effects Panel shows the active effects on the selected token in the top-right
corner of the canvas, so you can see and manage them without opening the
character sheet. Click an effect to see its description, remaining duration, and
expiration status, and click it again to close them. Only one effect is open at
a time. Double-click an effect to open its configuration. Right-click it to
enable, disable, or delete it, depending on your settings.

## Features

- View all effects (active, disabled, and passive) on your selected token in a convenient panel
- Click an effect to see its name, description, and remaining duration, and click again to dismiss it
- Double-click any effect to quickly access its configuration
- Customize right-click behavior to enable, disable, or delete effects with a single click
- Configure visibility settings for different effect types and adjust panel behavior to match your preferences
- Effects with Show Icon set to Always are shown in the panel even when passive effects are hidden
- Pick individual effects to always show or always hide, so you can surface a couple of important passives without turning on every passive. These choices are per player, override the visibility settings, and are managed from the toggle at the top of the panel
- Use `{{token.<path>}}` in an effect or item description to show a value from the token, such as `{{token.name}}`

![Selecting a token and clicking effects in the panel](https://raw.githubusercontent.com/DFreds/dfreds-module-docs/main/docs/free-modules/effects-panel/img/effects-panel.gif)

## Getting Started

### See the [documentation](https://www.dfreds-modules.com/free-modules/effects-panel) page for details.
