# Height

A Beat Saber (1.40.0) mod that gives you finer control over player height and room adjustment.

## Features

- **Precise player height**: choose any height between 0.01 and 2.5 instead of relying on auto-detection.
- **Finer room offset**: room offset adjustments move in smaller steps.
- **Finer room rotation**: room rotation changes in smaller steps.

## Requirements

- Beat Saber 1.40.0
- [BSIPA](https://github.com/bsmg/BeatSaber-IPA-Reloaded) ^4.3.5
- BS Utils ^1.14.0
- [BeatSaberMarkupLanguage](https://github.com/monkeymanboy/BeatSaberMarkupLanguage) ^1.12.0

## Installation

Copy `Height.dll` into your Beat Saber `Plugins` folder.

## Usage

1. Open **Settings > Mod Settings > Height**.
2. Tick **Enable Plugin**.
3. Set the **Height** slider (default 1.8, 0.01 increments).
4. Go to the Player Height settings and press the **Player Height** (auto-detect) button to apply your value.

While the plugin is enabled, room offset and rotation adjustments are also made finer.

## Building

Open `Height.sln` in Visual Studio and build. Make sure the Beat Saber path used by the project references (see `Height.csproj.user`) points to your installation.

## License

Released under the [MIT License](LICENSE).
