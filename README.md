# Configurations
Pre-tested Configurations for Marlin Firmware. Links below… To get pre-built firmware see [MarlinBuilds](//github.com/MarlinFirmware/MarlinBuilds) and to build your own firmware using these configurations, or your own older configurations, see [MarlinWebBuild](//github.com/MarlinFirmware/MarlinWebBuild).

> [!IMPORTANT]
> Before downloading configurations in ZIP format using the CODE button above you must select the correct branch for your version of Marlin.

## 2.1.3.x - Latest Major Version
*For most users.* The latest stable Marlin release and prior patches.

Version|Link|Download
---|---|---
2.1.3.1|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.1.3.1))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.1.3.1.zip))
2.1.3|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.1.3))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.1.3.zip))

### 2.1.2.x - Previous Release

Version|Link|Download
---|---|---
2.1.2.10|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.1.2.10))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.1.2.10.zip))
2.1.2.9|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.1.2.9))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.1.2.9.zip))
2.1.2.8|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.1.2.8))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.1.2.8.zip))
2.1.2.7|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.1.2.7))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.1.2.7.zip))
2.1.2.6|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.1.2.6))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.1.2.6.zip))
2.1.2.5|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.1.2.5))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.1.2.5.zip))
2.1.2.4|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.1.2.4))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.1.2.4.zip))
2.1.2.3|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.1.2.3))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.1.2.3.zip))
2.1.2.2|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.1.2.2))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.1.2.2.zip))
2.1.2.1|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.1.2.1))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.1.2.1.zip))
2.1.2|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.1.2))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.1.2.zip))

## Current Development
*For contributors.* Cutting-edge Marlin firmware development with new and updated features.

Version|Link|Download|Notes
---|---|---|---
bugfix-2.1.x|([Browse](//github.com/MarlinFirmware/Configurations/tree/bugfix-2.1.x))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/bugfix-2.1.x.zip))|Latest merged development
import-2.1.x|([Browse](//github.com/MarlinFirmware/Configurations/tree/import-2.1.x))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/import-2.1.x.zip))|Latest unmerged submissions

## Example Options
Some examples cover several versions of a machine, or common upgrades such as a BLTouch. Each of these choices is an option with a name that starts with `OPTION_`, in the example's `Configuration.h`:

```cpp
//#define OPTION_USE_BLTOUCH      // Enable for an installed BLTouch
#define OPTION_PULLEY_TEETH 16    // :[16, 18, 20] X and Y pulley teeth
#define OPTION_PROBE_VERSION 0    // :{0:'No probe', 1:'Probe V1', 2:'Probe V2'} Probe
```

- Remove the `//` to enable an option, or change its value. The rest of the example follows it.
- [MarlinWebBuild](//github.com/MarlinFirmware/MarlinWebBuild) reads these lines to offer the options of an example.

To add an option to an example:

- Give it a name with the `OPTION_` prefix and put its `#define` at the start of a line. Use the prefix only for options that belong to the example, not for Marlin's own.
- Describe it in a comment on the same line. An option with a value lists the values it can have first, as `:[...]` or `:{...}`.
- For options that exclude each other, test them in one `#if ENABLED(OPTION_A)` / `#elif ENABLED(OPTION_B)` block.

## Older Releases - LTS
*For patching older Marlin.* Periodic patches are provided for older machines that are not yet formally supported in upstream Marlin.

### 2.1.1.x

Version|Link|Download
---|---|---
2.1.1|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.1.1))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.1.1.zip))
2.1|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.1))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.1.zip))

### 2.0.9

Version|Link|Download
---|---|---
2.0.9.13|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.9.13))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.9.13.zip))
2.0.9.12|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.9.12))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.9.12.zip))
2.0.9.11|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.9.11))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.9.11.zip))
2.0.9.10|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.9.10))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.9.10.zip))
2.0.9.9|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.9.9))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.9.9.zip))
2.0.9.8|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.9.8))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.9.8.zip))
2.0.9.7|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.9.7))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.9.7.zip))
2.0.9.6|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.9.6))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.9.6.zip))
2.0.9.5|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.9.5))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.9.5.zip))
2.0.9.4|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.9.4))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.9.4.zip))
2.0.9.3|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.9.3))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.9.3.zip))
2.0.9.2|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.9.2))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.9.2.zip))
2.0.9.1|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.9.1))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.9.1.zip))
2.0.9|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.9))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.9.zip))

### 2.0.8

Version|Link|Download
---|---|---
2.0.8.7|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.8.7))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.8.7.zip))
2.0.8.6|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.8.6))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.8.6.zip))
2.0.8.5|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.8.5))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.8.5.zip))
2.0.8.4|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.8.4))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.8.4.zip))
2.0.8.3|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.8.3))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.8.3.zip))
2.0.8.2|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.8.2))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.8.2.zip))
2.0.8.1|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.8.1))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.8.1.zip))
2.0.8|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.8))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.8.zip))

### 2.0.7

Version|Link|Download
---|---|---
2.0.7.5|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.7.5))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.7.5.zip))
2.0.7.4|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.7.4))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.7.4.zip))
2.0.7.3|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.7.3))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.7.3.zip))
2.0.7.2|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.7.2))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.7.2.zip))
2.0.7.1|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.7.1))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.7.1.zip))
2.0.7|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.7))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.7.zip))

### 2.0.6

Version|Link|Download
---|---|---
2.0.6.3|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.6.3))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.6.3.zip))
2.0.6.2|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.6.2))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.6.2.zip))
2.0.6.1|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.6.1))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.6.1.zip))
2.0.6|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.6))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.6.zip))

### 2.0.5 and Earlier

Version|Link|Download
---|---|---
2.0.5|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.5))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.5.zip))
2.0.4|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.4))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.4.zip))
2.0.3|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.3))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.3.zip))
2.0.2|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.2))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.2.zip))
2.0.1|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.1))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.1.zip))
2.0.0|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-2.0.0))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-2.0.0.zip))
1.1.9|([Browse](//github.com/MarlinFirmware/Configurations/tree/release-1.1.9))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/release-1.1.9.zip))

## Legacy Development
*Submit patches for Marlin 2.0.x*

Version|Link|Download|Notes
---|---|---|---
bugfix-2.0.x|([Browse](//github.com/MarlinFirmware/Configurations/tree/bugfix-2.0.x))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/bugfix-2.0.x.zip))|Pending patches for Marlin 2.0.x.
import-2.0.x|([Browse](//github.com/MarlinFirmware/Configurations/tree/import-2.0.x))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/import-2.0.x.zip))|Patches to Marlin 2.0.x configurations.
