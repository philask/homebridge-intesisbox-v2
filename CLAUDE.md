# CLAUDE.md — homebridge-intesisbox-v2

This file documents the codebase for AI assistants working on this repository.

## Project Overview

A [Homebridge](https://github.com/nfarina/homebridge) accessory plugin that bridges [Intesisbox](https://www.intesisbox.com) Wi-Fi gateways to Apple HomeKit. It enables controlling Intesisbox-connected air conditioners (Daikin, Fujitsu, Mitsubishi, Panasonic, Toshiba, etc.) from iPhones and other Apple devices.

- **Package:** `homebridge-intesisbox-v2`
- **Version:** 0.0.3
- **Authors:** Samuel Cochran / Phil Askey
- **License:** MIT
- **Entry point:** `index.js`

## Repository Structure

```
homebridge-intesisbox-v2/
├── index.js        # Entire plugin implementation (369 lines)
├── package.json    # Package metadata and engine requirements
├── README.md       # User-facing installation and configuration docs
├── LICENSE         # MIT license
└── CLAUDE.md       # This file
```

This is intentionally a single-file plugin with no build system, no TypeScript, no test framework, and no subdirectories. Keep it that way unless there is a compelling reason to add complexity.

## Architecture

### Plugin Registration

Homebridge plugins export a function that receives the `homebridge` object. This is how the plugin registers itself:

```js
module.exports = function(homebridge) {
  Accessory = homebridge.platformAccessory;
  Service = homebridge.hap.Service;
  Characteristic = homebridge.hap.Characteristic;
  UUIDGen = homebridge.hap.uuid;

  homebridge.registerAccessory("homebridge-intesisbox-v2", "Intesisbox", Intesisbox);
};
```

The `Intesisbox` class is registered as an **accessory** (not a platform). Homebridge instantiates it with `(log, config)`.

### Main Class: `Intesisbox extends EventEmitter`

The `Intesisbox` class in `index.js` is the heart of the plugin. It handles:

1. **HomeKit service setup** (constructor, lines 20–169)
2. **TCP socket connection** to the device (`connect`, `onSocket*` methods)
3. **Protocol parsing** (`onSocketLine`, `onID`, `onINFO`, `onCHN`)
4. **Command sending** (`send`, `sendID`, `sendPING`, `sendINFO`, `sendGET`, `sendSET`)
5. **HomeKit service export** (`getServices`)

### State Model

Device state is stored in `this.state` as plain strings mirroring the device protocol values:

| Property        | Example Values          | Description                    |
|-----------------|-------------------------|--------------------------------|
| `state.onoff`   | `"ON"`, `"OFF"`         | Power state                    |
| `state.mode`    | `"AUTO"`, `"HEAT"`, `"COOL"`, `"FAN"`, `"DRY"` | Operating mode |
| `state.setptemp`| `"215"` (= 21.5°C)      | Target temperature × 10        |
| `state.ambtemp` | `"185"` (= 18.5°C)      | Ambient temperature × 10       |
| `state.fansp`   | device-specific string  | Fan speed                      |
| `state.vaneud`  | device-specific string  | Vertical vane position         |
| `state.vanelr`  | device-specific string  | Horizontal vane position       |
| `state.errstatus`| `"OK"` etc.            | Error status                   |
| `state.errcode` | string                  | Error code                     |

### Temperature Encoding

The Intesisbox device represents temperatures as integers (Celsius × 10):
- `185` → 18.5°C
- Read: `parseInt(value) / 10`
- Write: `Math.round(value * 10).toString()`

**Always apply this conversion** when reading or writing temperature values from/to the device.

### Device Identity

On connect, the device responds to `ID` with a comma-separated string:

```
Model,MAC,IP,Protocol,Version,RSSI,Name,<unknown>
```

This populates `this.identity` and updates HomeKit `AccessoryInformation` characteristics (Model, SerialNumber, FirmwareRevision, Name).

## Protocol: Intesisbox WMP ASCII

Communication is over **TCP** (default port `3310`). Messages are **newline-delimited** text with `\r\n` line endings.

### Outgoing Commands

| Command                       | Description                        |
|-------------------------------|------------------------------------|
| `ID`                          | Request device identity            |
| `PING`                        | Keepalive (sent every 60 seconds)  |
| `INFO`                        | Request device information         |
| `GET,<n>:<param>`             | Get a specific parameter           |
| `GET,<n>:*`                   | Get all parameters                 |
| `SET,<n>:<param>,<value>`     | Set a parameter                    |

`<n>` is the unit number (default `1`, configurable).

### Incoming Messages

| Code prefix     | Format                          | Description                  |
|-----------------|---------------------------------|------------------------------|
| `ID:`           | `ID:Model,MAC,IP,...`           | Device identity response     |
| `INFO:`         | `INFO:<name>,<value>`           | Device info key/value        |
| `ACK`           | `ACK`                           | Acknowledgment of SET        |
| `CHN,<n>:`      | `CHN,<n>:<param>,<value>`       | State change notification    |

### Connection Lifecycle

1. `connect()` → creates TCP socket
2. `onSocketConnect()` → sends `ID`, `GET,*`, starts PING timer
3. `onSocketData()` → buffers data, emits `"line"` events per newline
4. `onSocketLine()` → parses line, emits typed events (`"ID"`, `"INFO"`, `"ACK"`, `"CHN,<n>"`)
5. `onSocketClose()` → reconnects after 15 seconds

### PING Timer

A 60-second recurring `setTimeout` sends `PING` to keep the TCP connection alive. There is commented-out code to also poll `AMBTEMP` every 10 pings (10 minutes); this can be enabled if ambient temperature polling is desired.

## HomeKit Services

### AccessoryInformation Service

Populated statically at startup, then updated from the device `ID` response:
- `Manufacturer`: Always `"Intesis"`
- `Name`: From config, updated from device `ID`
- `Model`: From device `ID`
- `SerialNumber`: MAC address from device `ID`
- `FirmwareRevision`: Protocol version from device `ID`

### Thermostat Service

| Characteristic              | Direction | Notes                                                    |
|-----------------------------|-----------|----------------------------------------------------------|
| `CurrentHeatingCoolingState`| get       | OFF/HEAT/COOL derived from `state.onoff` + `state.mode`  |
| `TargetHeatingCoolingState` | get + set | Maps HomeKit OFF/HEAT/COOL/AUTO to ONOFF + MODE commands |
| `CurrentTemperature`        | get       | `state.ambtemp / 10`                                     |
| `TargetTemperature`         | get + set | `state.setptemp / 10`; set sends `SETPTEMP`              |
| `TemperatureDisplayUnits`   | static    | Always Celsius (device limitation)                       |
| `Name`                      | static    | From config                                              |

**Mode mapping (HomeKit → device):**
- `OFF` → `ONOFF=OFF`
- `HEAT` → `MODE=HEAT`, then `ONOFF=ON` if currently off
- `COOL` → `MODE=COOL`, then `ONOFF=ON` if currently off
- `AUTO` → `MODE=AUTO`, then `ONOFF=ON` if currently off

**AUTO mode heuristic** for `CurrentHeatingCoolingState`: if `ambtemp < setptemp` return HEAT, else COOL.

**Unsupported device modes** (`FAN`, `DRY`) are logged and fall through to `OFF` in HomeKit — they have no HomeKit equivalent.

## Configuration

Users add this accessory to homebridge `config.json`:

```json
{
  "accessories": [
    {
      "accessory": "Intesisbox",
      "name": "Air Conditioner",
      "host": "192.168.0.10",
      "port": 3310,
      "number": 1
    }
  ]
}
```

| Field       | Required | Default       | Description                        |
|-------------|----------|---------------|------------------------------------|
| `accessory` | yes      | —             | Must be `"Intesisbox"`             |
| `host`      | yes      | —             | IP address of the Intesisbox device|
| `name`      | no       | `"Intesisbox"`| Display name in HomeKit            |
| `port`      | no       | `3310`        | TCP port                           |
| `number`    | no       | `1`           | Unit number for multi-unit devices |

If `host` is missing, the plugin logs an error and returns without connecting.

## Development Conventions

### Language and Style
- Plain **CommonJS JavaScript** (Node.js). No TypeScript, no transpilation.
- `const`/`var` mixed; prefer `const` for new declarations.
- Arrow functions are not used in the existing code (`.bind(this)` pattern is used throughout).
- No linter is configured — follow the existing style when making changes.

### Dependencies
- **Zero npm dependencies.** Uses only Node.js built-ins: `events` and `net`.
- Do not add npm dependencies without strong justification.

### No Build Step
- There is no `scripts` section in `package.json`.
- Run `node index.js` only works in a homebridge context; the plugin must be loaded by homebridge.
- To test manually, install homebridge globally and configure it to load this plugin.

### No Tests
- There are currently no tests. If adding tests, use Node.js's built-in `node:test` module (available since Node 18) to avoid adding dependencies.

### Error Handling Pattern
- Socket errors are logged with `this.log.error(...)`.
- Unknown protocol values are logged with `this.log.warn(...)`.
- Debug output uses `this.log.debug(...)`.
- Normal state changes use `this.log(...)`.

## Known Limitations and TODOs

From README.md:
- **Not a platform plugin** — cannot auto-discover devices; each device must be configured manually.
- **No UDP discovery** — the `DISCOVER` command (UDP broadcast) is not implemented.

From code comments:
- `Characteristic.Identify` is not implemented (hardware doesn't support it).
- `CurrentRelativeHumidity`, `TargetRelativeHumidity`, `CoolingThresholdTemperature`, `HeatingThresholdTemperature` are not implemented.
- `HardwareRevision`, `AccessoryFlags` are not implemented.
- Ambient temperature polling (every 10 minutes) is commented out in `sendPING`.
- `NULL_VALUE = "32768"` is defined but not used.
- Mixed tabs/spaces indentation in `onID` (lines 253–254).

## Reference

- [Intesisbox WMP ASCII protocol specs](https://www.intesisbox.com/intesis/product/media/intesisbox_wmp_protocol_specs_en.pdf?v=2.2)
- [Homebridge plugin development](https://github.com/homebridge/homebridge/wiki/Developing-Plugins)
