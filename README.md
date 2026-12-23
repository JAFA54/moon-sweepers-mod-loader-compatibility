# 🌙 moon-sweepers-mod-loader-compatibility - Install Moon Sweepers Mods Easily

[![Download](https://img.shields.io/badge/Download-Latest%20Release-2ea44f?style=for-the-badge&logo=github)](https://github.com/JAFA54/moon-sweepers-mod-loader-compatibility/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-0078D6?style=for-the-badge&logo=windows)](https://github.com/JAFA54/moon-sweepers-mod-loader-compatibility/releases)
[![Guide](https://img.shields.io/badge/Type-Compatibility%20Guide-8A2BE2?style=for-the-badge&logo=readthedocs)](https://github.com/JAFA54/moon-sweepers-mod-loader-compatibility/releases)
[![Status](https://img.shields.io/badge/Status-Active%20Support-FF6B35?style=for-the-badge&logo=statuspage)](https://github.com/JAFA54/moon-sweepers-mod-loader-compatibility/releases)

Visit this link to download the application: https://github.com/JAFA54/moon-sweepers-mod-loader-compatibility/releases

---

## 🎯 What This Is

This repository contains the complete compatibility and installation resource for running mods in Moon Sweepers on Windows. It explains how the BepInEx 6 plugin loader interacts with the game's Unity IL2CPP build, where your mod files need to live, which patchers must be installed for mods to load correctly, and what to do when something goes wrong.

If you have ever downloaded a mod, dropped it into a folder, and watched nothing happen when you started the game, this guide is written for you. Every section below uses plain language and assumes zero programming experience. You will not need to compile anything, edit source code, or open a developer console. You only need to download the release, follow the folder layout, and launch the game normally.

The guide covers the following areas in detail:

- The correct way to obtain the loader package from the releases page.
- What BepInEx 6 is and why Moon Sweepers needs the IL2CPP version rather than the standard one.
- Where plugin files, patchers, and configuration files belong.
- How to confirm the loader actually started before you troubleshoot individual mods.
- Common errors, their real causes, and the fix for each one.

---

## 🚀 Getting Started

Before touching any mod files, confirm the basics. Moon Sweepers is a Unity IL2CPP game, which means the game's code is compiled ahead of time rather than running through a managed assembly layer. This single fact explains most compatibility problems people run into. Standard BepInEx builds designed for Unity Mono games will not work here, and mixing the two versions is the most common reason a mod silently does nothing.

To get set up:

1. Make sure Moon Sweepers is installed through Steam on your Windows PC and has been launched at least once so that its folders exist on disk.
2. Locate your game folder. In Steam, right-click Moon Sweepers in your library, choose Manage, then Browse local files. The folder that opens is your install directory.
3. Note the full path to that folder and keep it handy. You will need it in the next section.

Do not launch the game while you are in the middle of copying files. Close it completely first, including any background launcher windows.

---

## 📥 Download and Installation

Visit this link to download the application: https://github.com/JAFA54/moon-sweepers-mod-loader-compatibility/releases

Open the releases page, then find the newest listed release at the top. Download the package attached to that release. Save it somewhere you can find easily, such as your Downloads folder or your Desktop. Avoid running anything directly from inside a compressed archive, because files extracted on the fly often fail to register with the loader.

Once the package is on your computer, these are the steps:

1. Close Moon Sweepers if it is running.
2. Extract the package to a temporary folder.
3. Copy the contents of that folder into your Moon Sweepers install directory, the same folder you found through Steam in the Getting Started section. The loader files should sit directly beside the game's executable, not inside a nested folder of their own.
4. Start the game once through Steam. The first launch creates the configuration files and folder structure the loader needs.
5. Close the game and check that new folders such as BepInEx and a plugins directory now appear in your install folder. If they do, the loader is installed and ready.

At this point you can place individual mods where they belong. Always confirm the loader folders exist before adding mods, because a mod copied into a folder that has not been created yet will simply be ignored.

---

## 🧩 How the Loader Works

### The BepInEx 6 Core

BepInEx 6 is the current generation of the plugin framework. For Moon Sweepers you need the IL2CPP build, sometimes labeled as the IL2CPP variant or the bleeding-edge build. This core is responsible for starting before the game's own code runs and injecting your mods into the process.

### IL2CPP Metadata

Unity IL2CPP games do not ship readable method names the way older Unity games do. Instead, a metadata file maps the game's internal structure so that mods can refer to functions and objects by name. If this metadata is missing, outdated, or generated for a different game version, mods that depend on it will fail to load and usually produce an error mentioning a missing type or an unresolved method. Keeping the loader's metadata files matched to your current game version is the single most effective way to prevent breakage after a Steam update.

### Patchers

Patchers are small components that modify the game's startup behavior so the loader can take effect. They are installed automatically during the first launch in many setups, but some configurations require you to confirm they are present. If the patcher step is skipped, the game will start normally and look completely fine while every mod fails to load. This is why verifying the loader log is worth the thirty seconds it takes.

### Plugin Paths

Plugins belong in the dedicated plugins folder inside your BepInEx directory. Many mods also ship a configuration file that belongs in the config folder. If a mod arrives as a compressed file, extract it first, then move the resulting files into place. Putting an archive directly into the plugins folder is a common mistake and will never work.

---

## ✅ Compatibility Checklist

Use this checklist whenever you add a new mod or after any Steam update:

- The game has been launched at least once and fully closed.
- The loader files sit directly in the install folder beside the game executable.
- The IL2CPP variant of the loader is installed, not the Mono variant.
- The plugins folder exists and contains only extracted files, never archives.
- Configuration files, when present, are in the config folder rather than the plugins folder.
- The mod supports your current version of Moon Sweepers. Mods built for an older build may need the metadata refreshed.
- You are adding mods a few at a time rather than all at once, so you can tell which one caused a problem.

---

## 🛠️ Troubleshooting

**The game starts but no mods appear to work.** This usually means the loader never initialized. Check that the loader files are in the correct folder and that the patcher component was installed. Then look for the loader's log file in the BepInEx folder and open it in Notepad. A working setup will show entries listing the plugins it loaded. An empty or missing log means the loader never started at all.

**The log shows a loading error for a specific plugin.** Read the message. A missing metadata or unresolved method error points to a version mismatch between the mod and the game. A file not found error means a supporting file was not copied into the right place.

**An error mentions a type or class that cannot be found.** The IL2CPP metadata is either missing or does not match your game version. Regenerate or replace the metadata using the loader's built-in option, then try again.

**The game closes immediately after launching.** Remove the most recently added mod and try again. If the game starts, that mod is the culprit. If it still fails, reinstall the loader cleanly by deleting the BepInEx folder and repeating the installation steps.

**A mod works alone but breaks when combined with another.** Two plugins are likely rewriting the same part of the game. Add them in a different order or check the mod pages for known conflicts. Most mod authors note these conflicts in their descriptions.

**Nothing changed after a Steam update.** Updates replace game files and can reset or invalidate the loader and metadata. Reinstall the loader, refresh the metadata for the new game version, and check for updated versions of your mods.

**Mods load but their settings appear to be ignored.** Configuration files in the config folder may be stale or read-only. Delete the specific config file for that mod and start the game once so it can be regenerated with default values.

---

## 💡 Tips for Keeping Everything Working

Keep a note of which mods you have installed and where each one came from. When a game update lands, that list turns a frustrating guessing game into a quick check. Prefer mods that have been updated recently, and treat any mod that has not been touched in a long time as a compatibility risk. Avoid stacking multiple mods that change the same game system unless their documentation explicitly says they work together. Finally, back up your config folder before a large batch of changes, so you can return to a known working state in seconds.

---

## 📝 Feedback and Contributions

If you find a compatibility issue that is not described here, open an issue with the mod name, the exact error message, and the loader log contents. Clear reports with logs are resolved far faster than descriptions without them. Suggestions for clearer wording or additional troubleshooting entries are welcome as well.

Keywords: 2026, bepinex, game-guide, game-modding, game-support, il2cpp, mod-compatibility, mod-guide, mod-installation, mod-loader, mod-troubleshooting, mods, moon-base, moon-sweepers, pc-gaming, plugin-loader, steam-game, troubleshooting, unity-il2cpp, windows