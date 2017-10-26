The configuration file can be found in `dist/config.js` - alternatively the TypeScript version can be found [here](https://github.com/robertmain/jukebox/blob/master/src/config.ts)
## Web Server Configuration
| Configuration Option     | Description    |
| :-                       | :-             |
|`webServer.bind_address`  | The address to bind the web server to. Setting this to `localhost`(defaults to `0.0.0.0`) will prevent external access to the API |
| `webServer.port`         | The port you wish to run the API on. Remember that setting this < 1024 on *NIX will require `sudo` |

## Adapter Configuration

### Disk Adapter
| Configuration Option     | Description                                                      |
| :-                       | :-                                                               |
| `songs_directory`        | The directory the application should attempt to resolve songs in(this should not have a trailing slash) |