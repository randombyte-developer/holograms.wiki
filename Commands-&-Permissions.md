# Commands & Permissions

*For examples see [Common workflow](https://ore.spongepowered.org/RandomByte/Holograms/pages/Common%20workflow).*

Command | Alias | Permission | Description
--- | --- | --- | ---
`/holograms create <text>` | | | Creates a one line Hologram with specified text. The text can be formatted [as described here](https://github.com/randombyte-developer/kosp/blob/master/InstructionsForPluginUsers.md#texts)(only colors and styles ofc).
`/holograms createMultiLine <numberOfLines>` | cml | | Creates the specified amount of Holograms which creates the effect of a multiline-Hologram.
`/holograms createMultiLine <text> ` | cml | | Creates a multiline Hologram. Each line can be separated by a `%`-symbol.
`/holograms list [maxDistance]` | | | Lists nearby Holograms in specified distance or otherwise in a radius of 10 blocks.
`/holograms` | | | Shortcut for `/holograms list`, doesn't accept `maxDistance`.

## Text buttons
When executing `/holograms list` or only `/holograms` you see a list of the nearby Holograms and buttons next to them.

Text button | Meaning
--- | ---
`[TP]` | Teleports player to Hologram
`[CP]` | Copies Hologram to player's feet
`[MV]` | Moves Hologram to player's feet
`[TEXT FROM FILE]` | Sets the text from the `config/holograms/input.txt`-file to the Hologram, every formatting that can be used for the create commands is available for use in the input file.
`[DEL]` | Deletes the Hologram