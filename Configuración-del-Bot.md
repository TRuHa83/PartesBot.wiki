The `config.json` file defines the operational parameters of PartesBot. This file is located in the configured directory (`/Config`). If the file does not exist when the bot starts, a `config.json` with all values set to null will be automatically generated.

### Default Structure of `config.json`
```json
{
  "BOT": false,
  "NAME": null,
  "ENTRY": null,
  "EXIT": null,
  "REGISTRATION": null,
  "RESET": null
}
```
### Description of Parameters
* `BOT` (boolean): Indicates whether the bot will start automatically (true) or remain inactive (false).
* `NAME` (string): Defines the user's name, default is null.
* `ENTRY` (string): Registered entry time, default is null.
* `EXIT` (string): Registered exit time, default is null.
* `REGISTRATION` (string): Automatic start time for registration, default is null.
* `RESET` (string): Time at which the bot will end the day, blocking further modifications, default is null.

### Requirements

This must be configured to start the bot. It can be configured by editing the file or directly from the bot itself.