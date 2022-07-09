Ex patches are plaintext files with the .expatch extension that can be used to easily create cheat engine style assembly hooks and text replacement.
They support [signature scanning](https://reloaded-project.github.io/Reloaded-II/CheatSheet/SignatureScanning/) for both hooks and replacements, making them very useful for actively developed games.

## Usage
Using them is exactly the same as using regular patches, simply build any [Aemulus](https://github.com/TekkaGB/AemulusModManager/) package that uses them and they will be automatically loaded when you launch the game as long as you have Inaba Exe Patcher enabled in Reloaded. You can also manually place your `.expatch` files inside of the `mods/patches` folder in your installation of the game however, it is highly recommended that you instead make use of [Aemulus](https://github.com/TekkaGB/AemulusModManager) packages

## Creation
To create ex patches firstly create a plaintext file with the `.expatch` extension inside of a `patches` folder in an [Aemulus](https://github.com/TekkaGB/AemulusModManager) package (you can also use subdirectories of the `patches` folder if you'd like). For information about actually putting content into your patches check out either the [[Function Hooks]] or [[Replacements]] pages depending on what you need (you can use both functions and replacements in a single `.expatch` file if you want to).