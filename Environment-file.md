# Environment file

The systemd service for the game server relies on the environmet file for certain configuration options. It is located in the environment directory for each instance of the dedicated server. It can be modified at any point in time but only when the server instance is not running.

Variables in the environmet file and their meaning:

| Variable | Meaning |
| ------- | ----------- |
| `GALAXY_NAME=` | The current name of your galaxy. |
| `STEAMID64=` | Your 64bit SteamID to make sure you are the admin of the server. |
| `GALAXY_PATH=` | The folder where the galaxies should be stored. |

-------------------------
