CoskLoader

CoskLoader is a self-hosted companion to Crafty Controller for managing Minecraft Java servers. It runs as a web dashboard and a Chrome or Brave side panel.

This repository contains the public project overview and website. The application source and home server configuration are private.

What it does

- Browse Modrinth mods and modpacks by Minecraft version and loader.
- Check installed mods, identify duplicates and review dependencies before installing.
- Import local CurseForge server ZIPs and launcher folders. Review client-only exclusions, uncertain mods, configuration files and datapacks.
- Choose an existing server or request a new named server through Crafty Controller.
- View server statistics, logs and files, and confirm console commands.

Example workflow

An administrator selects a modpack, names a new server, and chooses a port and memory limit. CoskLoader previews the files and flags compatibility concerns. After confirmation, it requests a server from Crafty, verifies the returned server ID and installs the reviewed files. The administrator checks the result before starting Minecraft.

Proposed CurseForge API use

The goal is to let an administrator search for projects, compare compatible releases, check dependencies and install files that authors permit third-party tools to download. Restricted downloads would direct the administrator to the original CurseForge project page. The project does not offer a public file mirror.

Project status

Personal project under development. The public website is informational and has no connection to the private dashboard. CoskLoader is an independent project and is not affiliated with Crafty Controller, CurseForge, Overwolf, Modrinth or Mojang.
