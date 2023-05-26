This page will walk you through how to set up your own instance of a `pokebot-bizhawk`.

Please follow this guide carefully before asking for help in the `#bot-support❓` channel. If you do need help, please provide a clear and concise description of your issues, along with any screenshots and error logs.

## Step 1: Installing Requirements
First up, you will need to install a few things:

### Python
Download and install the [latest version of Python](https://www.python.org/downloads/) (important: during the install, tick `Add python.exe to PATH`).

![](https://raw.githubusercontent.com/40Cakes/pokebot-bizhawk/main/.github/wiki/images/pythonPATH.png)

### Bizhawk (Emulator)
Download and install [Bizhawk prereqs](https://github.com/TASEmulators/BizHawk-Prereqs/releases), under Assets > `bizhawk_prereqs_vx.x.x.zip ` (this includes .NET and other frameworks for Bizhawk to run).

![](https://raw.githubusercontent.com/40Cakes/pokebot-bizhawk/main/.github/wiki/images/bizhawkPrereqs.png)

Download and extract [Bizhawk (emulator) **2.9** ](https://github.com/TASEmulators/BizHawk/releases/tag/2.9) (extract this somewhere you will remember, your save data will saved in `GBA/SaveRAM` so make sure you back it up if you ever upgrade Bizhawk).

![](https://raw.githubusercontent.com/40Cakes/pokebot-bizhawk/main/.github/wiki/images/bizhawkDownload.png)

Run `EmuHawk.exe` to launch Bizhawk.

Load up and start a supported game (bring you own ROM, please do not ask anyone in Discord for them).

#### Recommended Bizhawk Settings
Config > Hotkeys > Tools > Change the keybind for "Lua Console" (I just use the `L` key for Lua).

Config > Customize... > Untick `Pause when menu activated`, also tick `Run in background`.

Tools > Lua Console > File > Recent Scripts > Tick `Autoload Script` (this saves a lot of clicking if you're constantly restarting the Lua script in Bizhawk).

To display gamepad inputs on-screen go to View > tick `Display Input`.

### Step 2: Download The Bot
Download the latest copy of the bot [here](https://github.com/40Cakes/pokebot-bizhawk/archive/refs/heads/main.zip) (optionally `git clone` this repo if you know how to use git).

![](https://raw.githubusercontent.com/40Cakes/pokebot-bizhawk/main/.github/wiki/images/botDownload.png)

Make a new folder called `pokebot-bizhawk`.

Extract `pokebot-bizhawk-main.zip` into `pokebot-bizhawk`.

In  the `pokebot-bizhawk` folder you just extracted and install the required Python modules using one of the following options:

⚠ Warning: take caution and inspect `.bat` files you've downloaded from the Internet before running!
- Option 1: Run `requirements.bat` to automatically install the required Python modules.
- Option 2: Open a terminal in the `pokebot-bizhawk` folder and run `python.exe -m pip install -r .\requirements.txt`.

### Step 3: Modifying Config
Visit [Wiki:Config file](https://github.com/40Cakes/pokebot-bizhawk/wiki/Config-file) to learn how to configure the bot to run in the desired mode (default bot mode: Starter Pokemon soft resets).

### Step 4: Running The Bot
Set your trainer in the correct location for the `bot_mode` you have set in `config.yml` in step 3.

Open the Bizhawk Lua Console (Tools > Lua Console), then go to Script > Open Script and open `bizhawk.lua` from the `pokebot-bizhawk` folder (note: you will lose control of your trainer while `bizhawk.lua` is running, you can pause the Lua script at any time).

![](https://raw.githubusercontent.com/40Cakes/pokebot-bizhawk/main/.github/wiki/images/bizhawkLuaConsole.png)

Finally, start the Python script (the bot) by running `run.bat` file (or `python.exe .\bot.py` in a terminal)!