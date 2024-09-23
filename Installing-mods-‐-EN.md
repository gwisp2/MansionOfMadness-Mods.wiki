# My mods

[Voice4mom](https://github.com/gwisp2/voice4mom-doc/releases): voices all the texts in the game, transmitting them to the server and downloading the necessary audio files. Note: only english and russian languages are supported now.  
[Puzzleskip](https://github.com/gwisp2/Puzzleskip/releases): allows players to skip puzzles.  
[InvestigatorUnlocker](https://github.com/gwisp2/InvestigatorUnlocker/releases): allows to select investigators from boardgame extensions that you don't own. Useful if you have printed some investigator cards.

## Installation

### Step 1. Installing the mod loader

1. Go to the [BepInEx](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.2) page and download the archive [BepInEx_win_x86_5.4.23.2.zip](https://github.com/BepInEx/BepInEx/releases/download/v5.4.23.2/BepInEx_win_x86_5.4.23.2.zip).
2. Extract the downloaded archive into the game directory. Typically this is `c:\Program Files (x86)\Steam\steamapps\common\Mansions of Madness`.
3. Launch the game once. After this, a `BepInEx/plugins` folder will appear in the game directory.

### Step 2. Installing the mod

1. Download the mod from its page.
2. Place the downloaded .dll file in `BepInEx/plugins`.

### Step 3. Launching the game

Start the game and begin the scenario. If you have installed Voice4mom, all text messages will be voiced. If you have installed Puzzleskip, the puzzle can be skipped by holding the right mouse button for 3 seconds while solving the puzzle. If something is not working, check `BepInEx/LogOutput.log` for additional information.