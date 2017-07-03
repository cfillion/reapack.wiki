**ReaPack** is a package manager for [REAPER](http://www.reaper.fm), the Digital Audio Workstation.  
It handles the download/installation and update of REAPER resources (ReaScripts, JS effects, themes, native extensions, language packs and web browser interfaces).

#### Summary

1. [Installation](#installation)
2. [Setting up](#setting-up)
3. [Getting updates](#getting-updates)
4. [Finding packages](#finding-packages)
    1. [Actions](#actions)
    2. [Filtering](#filtering)
5. [Configuration](#configuration)
    1. [Repository settings](#repository-settings)
    2. [Global settings](#global-settings)
    3. [Import a repository](#import-a-repository)

## Installation

Download the corresponding file for your platform matching REAPER's architecture (not to be confused with the architecture of your operating system) from [ReaPack's website](https://reapack.com). Old versions are archived [here](https://github.com/cfillion/reapack/releases).

Follow these three steps to install ReaPack:

1. From REAPER: *Options > Show REAPER resource path in explorer/finder*
2. Put the downloaded file in the **UserPlugins** subdirectory (create it if it does not exist)
3. Restart REAPER

## Setting up

Upon first launch you are presented with the configuration dialog (*Extensions > ReaPack > Manage repositories*).
Each repository in the list contain a different set of packages. More can be added using the **Import** button (see [Import a repository](#import-a-repository)).

There is two primary way to install the resources included in the enabled repositories:

- Click on  **Browse Packages** and pick packages to install. See the [Finding packages](#finding-packages) section of this guide.
- To install everything in bulk instead, click on **Options** and enable **Install new packages when synchronizing**. Download will start after clicking on OK or Apply.

![Initial configuration](https://i.imgur.com/T0bq858.png)

> **Tip:** ReaPack features can also be accessed from the Action List. The ReaPack submenu may be missing if you customized the Extensions menu in REAPER (*Options > Customize menus/toolbar*).

## Getting updates

Run *Extensions > ReaPack > Synchronize Packages* regularly to refresh the enabled repositories and automatically update every installed packages (including ReaPack itself) to the latest stable version. This feature can be configured to install new packages and pre-releases as well (see [Configuration](#configuration)).

Alternatively you can manually select which packages to update (or downgrade) using the Package Browser. See [Finding packages](#finding-packages).

![Update Changelog](https://i.imgur.com/MuoW8iL.png)

## Finding packages

This section covers how to install a custom set of packages using the Package Browser (*Extensions > ReaPack > Browse packages*).

[![Package Browser](https://i.imgur.com/d71BlL3.png)](https://i.imgur.com/d71BlL3.png)

The first column at the left displays the package status:

Row 1 | Meaning | Row 2+ | Meaning
--- | --- | --- | ---
*Empty* | Package is uninstalled | *Empty* | No queued actions
i | Package is installed | I | Queued for installation
u | An update is available | R | Queued for uninstallation
p | Package is pinned | P | Pin status modified
o | Package is obsolete

The version column shows both the currently installed version and the latest one in the repository between parenthesis.

### Actions

Right click on a package or a selection of packages to get a menu of available actions:

![Package Actions](https://i.imgur.com/Fjy1Ece.png)  ![Selection Actions](https://i.imgur.com/ZJcGirF.png)

#### Per-package

Most of these are checkboxes that can be toggled:

- **Install &lt;version&gt;, Update to &lt;version&gt;:** Download and install the latest version of the package.
- **Reinstall &lt;version&gt;:** Reinstall the currently installed version.
- **Versions menu:** Install a specific version of the package, including pre-releases.
- **Pin current version:** Enabling this option will prevent this package from being automatically updated or detected as obsolete by the *Synchronize packages* feature.
- **Uninstall:** Remove the package from your computer. Settings and other files created by the package itself are kept.
- **About this package:** Show the package's documentation (if provided) and the changelog/file list of each available version.
- **About &lt;repository&gt;:** Open the repository's documentation (if provided) along with its contents and file list.

#### Selection-wide

These actions are shown when more than one package are selected. They don't act as toggle and only have an effect if the action makes sense on a given package.

- **Install/Update selection**: No effect on up to date installed packages.
- **Reinstall selection**: No effect on uninstalled packages.
- **Uninstall selection**
- **Clear queued actions**: Cancel any unapplied changes to the selected packages.

### Filtering

![Filtering Options](https://i.imgur.com/RamemQG.png)

Search in the list by typing words in the filter box. Put quotes around words to get exact matches (eg. `"midi editor" "note"`). Use `^` and `$` to match the start and end of a column's text. Words can be grouped with parenthesis (eg. `( midi note ) OR utility`). Add `NOT` before a word or a group to invert the search. Use `OR` between words/groups to match either ones.

Display tabs:

- **All:** Display every package matching the filter.
- **Queued:** Show the changes that will be applied when clicking on OK or Apply.
- **Installed:** Any installed packages regardless of other states.
- **Out of date:** If the repository has a newer version available for this package.
- **Obsolete:** These packages are not available anymore in their repository.
- **Uninstalled:** Packages you don't have yet.

The big button at the top right shows how many packages are currently displayed and how many are available in total. Click on it to get more options:

- Selecting the type of packages to show in the list
- Toggling whether to display the description of the packages or their raw filename (*Show descriptions*)
- Updating the package list without synchronizing (*Refresh repositories*)
- Quick access to the configuration dialog (*Manage repositories*)

## Configuration

This section covers ReaPack's configuration dialog (*Extensions > ReaPack > Manage repositories*).

### Repository settings

Right click on any repository to open the following menu:

![Repository settings](https://i.imgur.com/5dxPqgq.png)

- **Enable/Disable:** Disabled repositories are kept installed but won't be updated nor listed in the browser. Installed ReaScripts from disabled repositories are removed from the Action List until the repository is re-enabled.
- **Refresh:** Update the package list and metadata concerning this repository.
- **Install new packages...** Override **Install new packages when synchronizing** for this repository only (see [Global settings](#global-settings)).
- **Copy URL:** Put the index URL in the clipboard.
- **Uninstall:** Remove this repository entirely, including installed packages.
- **About &lt;repository&gt;:** Open the repository's documentation (if provided) along with its contents and file list.

### Global settings

Click on **Options** to get this menu:

![Global settings](https://i.imgur.com/1TzHKxV.png)

- **Install new packages when synchronizing**: Enabling this makes *Synchronize packages* install every new packages in the enabled repositories in addition to fetching updates. This setting can also be tweaked on a per-repository basis (see [Repository settings](#repository-settings)).
- **Enable pre-releases globally (bleeding edge)**: Use this mode to enable updates from a stable version to a pre-release. You can always manually select and install pre-releases from the *Package Browser* without having to enable this.
- **Prompt to uninstall obsolete packages:** Enable the detection of obsolete packages when synchronizing. A [prompt](https://i.imgur.com/iRBUVBY.png) is displayed with the option to keep or uninstall them.
- **Network settings:** Proxy configuration and advanced download settings.
- **Restore default settings**: Reset options to the factory defaults and restore altered or removed default repositories.

### Import a repository

Click on **Import** in the [configuration dialog](#configuration) or use the shortcut *Extensions > ReaPack > Import a repository* to add a third-party repository to ReaPack. You can find a list of free repositories on the website: https://reapack.com/repos.

![Importing a repository](https://i.imgur.com/nYQTGdq.png)

The URL to put in this dialog should have been given to you by the owner of the repository you whish to import. The golden rule of computer security applies to ReaPack repositories as well: don't install packages from untrusted sources.