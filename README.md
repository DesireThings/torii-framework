# Torii Framework

[![Build status](https://github.com/ShikkesoraSIM/torii-framework/actions/workflows/ci.yml/badge.svg?branch=master&event=push)](https://github.com/ShikkesoraSIM/torii-framework/actions/workflows/ci.yml)
[![GitHub release](https://img.shields.io/github/v/release/ShikkesoraSIM/torii-framework?label=release)](https://github.com/ShikkesoraSIM/torii-framework/releases/latest)
[![dev chat](https://discordapp.com/api/guilds/188630481301012481/widget.png?style=shield)](https://discord.gg/zeuKQquCSE)

A 2D game framework powering [Torii](https://github.com/ShikkesoraSIM/torii-osu) and [Torii Nova](https://github.com/ShikkesoraSIM/torii-osu#release-streams), forked from [osu!framework](https://github.com/ppy/osu-framework).

## Overview & Scope

Torii Framework maintains client-side rendering enhancements, low-latency input handling, font rendering optimizations, platform fixes, and graphics backends for Torii.

- **Torii Specifics**: Custom platform tweaks, frame-timing improvements, and rendering experimentations (including D3D12 / Nova stream testing).
- **Upstream Compatibility**: We periodically merge improvements from upstream [ppy/osu-framework](https://github.com/ppy/osu-framework). General-purpose game framework improvements that are not specific to Torii should preferably be proposed upstream first.

## Requirements

- A desktop platform with the [.NET 8.0 SDK](https://dotnet.microsoft.com/download) (Torii Nova experiments may require .NET 10).
- When running on Linux, ensure a system-wide `ffmpeg` installation is available for video decoding.
- An IDE with C# support, such as [Visual Studio 2022](https://visualstudio.microsoft.com/vs/), [JetBrains Rider](https://www.jetbrains.com/rider/), or [Visual Studio Code](https://code.visualstudio.com/).

### Building

Build configurations are included for standard .NET IDEs. When testing or building components, use the `VisualTests` project.

- Visual Studio / Rider users should load the project via one of the platform-specific `.slnf` files, rather than the main `.sln`.

### Code analysis

Code analysis can be run via:

```bash
./InspectCode.sh
```

or via PowerShell (`powershell ./InspectCode.ps1`).

## Contributing

Contributions can be made via pull requests to this repository.

- Check the [issue tracker](https://github.com/ShikkesoraSIM/torii-framework/issues) before taking on large refactors.
- New component development and bug fixes should be verified under `VisualTests`.
- Keep pull requests focused, single-responsibility, and testable.
- Join the Torii [Discord server](https://discord.gg/zeuKQquCSE) for development discussions and testing feedback.

## Licence

This framework is licensed under the [MIT licence](https://opensource.org/licenses/MIT). See the [LICENCE](LICENCE) file for details.

The BASS audio library (a dependency of this framework) is a commercial product. While it is free for non-commercial use, please ensure to [obtain a valid licence](http://www.un4seen.com/bass.html#license) if you plan on distributing any application using it commercially.
