This page covers the configuration of settings.yml. You can also see the default settings by opening the UltraColor.jar file and viewing the settings from there (you can’t edit them inside the jar file).

If you host your server on your local machine, use UTF-8 encoding. A strong recommendation is to use Notepad++ or Visual Studio Code while on Windows, or Atom for Windows, Mac, and other platforms.

## Folder Structure
- **localization/** - This is where all the message files are to customize the messages from the plugin.
- **data.db** - This is where all other plugin data (such as color statuses) are stored. DO NOT MANUALLY MODIFY THIS FILE AS THIS IS MACHINE-GENERATED!
- **settings.yml** - The main configuration.
- **allowed-hexes.yml** - This is where whitelisted hexes are stored. This file is useless if you have **Allow_Only_Certain_Hex_Colors** set to false in the settings file.
- **error.log** - This file is only generated if there’s an error with our plugin. Send this file to us and we’ll fix it!
- **players/** - This is where all player’s data (such as chat and name colors) are stored.
