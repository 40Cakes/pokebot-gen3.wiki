# Supported Operating Systems

| <img src="https://github.com/40Cakes/pokebot-gen3/assets/22874875/cca9a96d-52bd-4bf7-9381-6744cec36e99" alt="Windows" width="100" height="100"> | <img src="https://github.com/40Cakes/pokebot-gen3/assets/22874875/d083a16f-8977-41c8-9944-7a266f12b593" alt="MacOS" width="100" height="100"> | <img src="https://github.com/40Cakes/pokebot-gen3/assets/22874875/5bf03d52-c66c-42b0-b9bd-68e6b3b0d7ac" alt="Ubuntu" width="100" height="100"> | <img src="https://github.com/40Cakes/pokebot-gen3/assets/22874875/aa0265be-5023-4534-963d-e5c2ccdf8492" alt="Debian" width="100" height="100"> | <img src="https://github.com/40Cakes/pokebot-gen3/assets/22874875/bd316f64-5237-4af5-94a7-48199ced2d3a" alt="PopOS" width="100" height="100"> | <img src="https://github.com/40Cakes/pokebot-gen3/assets/22874875/b720b92c-0246-4941-ba21-155289cdfbd8" alt="Arch Linux" width="100" height="100"> |
| --- | --- | --- | --- | --- | --- |

- Windows
- MacOS
- Linux, tested and confirmed working on the following distros:
  - Ubuntu 23.04, 23.10
  - Debian 12
  - Pop!_OS 22.04 LTS
  - Arch Linux
# Requirements
Warning! If you are not running the bot in a Python [venv](https://docs.python.org/3/library/venv.html), a prompt will appear, asking to install required Python packages and download + extract [libmgba](https://github.com/hanzi/libmgba-py). If you're using Python for any other projects, it is **highly recommended** to use a venv to isolate these packages from your base environment.

## Windows
- [Python 3.12](https://www.python.org/downloads/windows/) **Windows installer 64-bit**

## MacOS
- [Python 3.12](https://www.python.org/downloads/macos/) **macOS 64-bit universal2 installer** or `brew install python@3.12`
- [mGBA 0.10.x](https://mgba.io/downloads.html) **macOS** or `brew install mgba`

Note: `brew` requires [Homebrew](https://brew.sh/) to be installed.

## Linux
- [Python 3.12](https://www.python.org/downloads/source/) or `sudo apt install python3.12`
- Install the following packages with `apt` or appropriate package manager: `sudo apt install python3-distutils python3-tk libmgba0.10 portaudio19-dev`
- If `libmgba0.10` is not available on your distro, you can manually install the [mGBA 0.10.x .deb package](https://mgba.io/downloads.html) which includes `libmgba0.10`

# Download the Bot
## Stable Releases
Visit the [releases](https://github.com/40Cakes/pokebot-gen3/releases) page for the latest stable releases, download the **pokebot-vX.X.X.zip** file.

The bot has an auto-updater that will check for new stable releases, once a day.

## Dev Releases
To download the latest dev releases, go to the top of the repo page > click the green **Code** button > **Download ZIP**.

Alternatively, if you'd like to be able to easily pull the latest dev releases, use git:
- Install [GitHub Desktop](https://desktop.github.com/) (you don't need an account)
- Click **Clone a repository from the Internet...**
- Use repository URL `https://github.com/40Cakes/pokebot-gen3.git` and choose a save location on your PC
- Click **Clone**
- Any time there's a new update, you can pull the latest changes by clicking **Fetch origin**, then **Pull origin**

## Optional
- [Windows Terminal](https://github.com/microsoft/terminal/releases) - recommended for full 🌈<span style="color:#FF0000">c</span><span style="color:#FF7F00">o</span><span style="color:#FFFF00">l</span><span style="color:#00FF00">o</span><span style="color:#00FFFF">u</span><span style="color:#CF9FFF">r</span>🌈 and  ✨emoji support✨ in the console output
- [Notepad++](https://notepad-plus-plus.org/) - recommended for syntax highlighting while editing `.yml` config files

# Run the Bot
- Place some **official** Pokémon .gba ROMs into the `roms/` folder
- Double click `pokebot.py` or run `python pokebot.py` in a terminal and follow the on-screen steps to create and/or select a profile

For help and support, reach out in Discord [#pokebot-gen3-support❔](https://discord.com/channels/1057088810950860850/1139190426834833528) or [raise an issue](https://github.com/40Cakes/pokebot-gen3/issues) on this repository.

The bot ships with the default mGBA input mapping, see [here](https://github.com/40Cakes/pokebot-gen3/wiki/%F0%9F%8E%AE-Emulator-Input-Mapping) for the default mapping, or customise them to your preference.

The bot will pause once a shiny is encountered. You **must** ensure you are able to escape battle **100% of the time**, otherwise the bot will get stuck. Auto-catching and other features will be added in due time.
If you have a save from mGBA that you'd like to import and use with the bot, then you will need to import the save state.

# Import a Save
- In mGBA (standalone), run a game and load into the save file
- **File** > **Save State File...** > **Save**
- Double click `pokebot.py` or run `python pokebot.py` in a terminal > type a profile **name** > click **Load Existing Save**
- Open the save state file you just saved
- A new bot profile will be created in the `profiles/` folder, and launched

# Tips/Tricks
- Set **TEXT SPEED** to **FAST**
- Set **BATTLE SCENE** to **OFF**
- Utilise [repel tricks](https://bulbapedia.bulbagarden.net/wiki/Appendix:Repel_trick) to boost encounter rates of target Pokémon
- Using modes [Spin](https://github.com/40Cakes/pokebot-gen3/wiki/%F0%9F%94%84-Spin) or [Bunny Hop](https://github.com/40Cakes/pokebot-gen3/wiki/%F0%9F%9A%B2-Bunny-Hop), repels will become effectively infinite + steps won't be counted in Safari Zone
- Use a lead Pokémon with encounter rate boosting [abilities](https://bulbapedia.bulbagarden.net/wiki/Category:Abilities_that_affect_appearance_of_wild_Pok%C3%A9mon), such as **[Illuminate](https://bulbapedia.bulbagarden.net/wiki/Illuminate_(Ability))**
- Use a lead Pokémon with a [short cry](https://docs.google.com/spreadsheets/d/1rmtNdlIXiif1Sz20i-9mfhFdoqb1VnAOIntlr3tnPeU)
- Use a lead Pokémon with a single character nickname
- Don't use a shiny lead Pokémon (shiny animation takes a few frames at the start of every battle)
