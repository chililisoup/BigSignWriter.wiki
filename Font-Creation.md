## Getting Started
Fonts are loaded either through resource packs, or through your user fonts folder.

Resource packs can define fonts by adding them to `assets/<namespace>/bigsignwriter/`.

The user fonts folder is located at `config/bigsignwriter/fonts/`, easily accessible through the "Open User Fonts Folder" button in the mod's config screen.

Within the mod's config screen, you are able to create local copies of any of the preexisting fonts and symbol packs, which may serve as a useful reference. These will be stored in your user fonts folder.

There is no technical difference between fonts and symbol packs. Font files can define a set of characters and/or symbols, and will be displayed accordingly.

## Creating Characters/Symbols (Glyphs)
Glyphs in the mod are composed of Unicode characters, such as this block character `█`, across multiple lines. Each Unicode character has a fixed integer width in-game. For example, that block character has a width of 9. A space has a width of 4, and this no-break space ` ` has a width of 5.

Each line in your glyph should have characters whose widths all add up to the same number. This can be easily checked by attempting to save your character to your user symbols in the symbol menu, which will either save successfully or let you know where the lines' widths differ. That also serves as a quick way to copy your glyph into a working font file.

A massively helpful tool to aid in this process is [Symbol Chat](https://modrinth.com/mod/symbol-chat), which adds a menu where you can filter every available Unicode character by their width and/or name.

All space characters in the vanilla Minecraft font have widths of 0, 4, 5, or 9. The section sign (§, `\u00A7`) is a special character whose width is not 6 and cannot be used for any purpose. This means gaps of width 1, 2, 3, 6, 7, or 11 are not easy to fill and must be supplemented with other characters, such as 1-wide dots. Not every 1-wide dot will work however, as dots from right to left languages may break your signs.

## Font Creation Tools
For pixel based fonts, https://bigfontfoundry.chililisoup.dev/ can be used to quickly convert images into working fonts made up of Unicode octant characters. The fonts it outputs require a fair bit of manual cleanup moving gap-filling dots around to more aesthetically pleasing positions.

For other fonts, there is a currently unreleased tool created by adhillisepic, which was used for the Queats, Queatlets, and Plains fonts. The tool allows you to design fonts within Affinity using whichever Unicode characters you'd like. The fonts output from here don't require any cleanup, as you'd have already handled it in Affinity.