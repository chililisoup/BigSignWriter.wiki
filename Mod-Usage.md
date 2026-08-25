Big Sign Writer is a client-side mod that adds onto vanilla Minecraft's sign edit screen. From there, the mod's fonts and symbol packs are easily accessible.

The mod is highly configurable, with an in-game config screen accessible by default through the sign edit screen, or [Mod Menu](https://modrinth.com/mod/modmenu) on Fabric and NeoForge's mod list. The config file can also be found at `config/bigsignwriter/config.json` within the root Minecraft directory.

## Tips
The tall text cursor used while the mod is in-use can move left and right between large characters. Holding CTRL allows you to jump to the left and right of the sign, or clear the working area when paired with Backspace. Pressing enter moves the cursor down by the height of the current font, while using the arrow keys allows you to move it by individual lines.

Unwanted fonts and symbols packs may be hidden through the mod's config screen. Fonts containing symbols, such as the Default font, have a shared visibility between the font selector and symbol menu.

### User Symbols
Through the symbol menu in the sign edit screen, you are able to save the current sign's content as a custom symbol. Saved symbols are stored in `config/bigsignwriter/fonts/user_symbols.json`. To delete a symbol, you currently have to manually edit that file and remove the unwanted symbol's entry.

Custom symbols must have a consistent width across all lines to be saved. Upon encountering an inconsistent width error, you may type a space using an equivalent height font to quickly even out each line's width.

## Troubleshooting
Some resource packs may alter the characters used in the mod's fonts, causing them to break. Try disabling all resource packs, rejoining your world, then see if newly typed characters appear correctly.

There may be [an issue](https://github.com/chililisoup/BigSignWriter/issues/16) with Minecraft Realms worlds sometimes not accepting signs created with the mod.

If the mod's buttons are not appearing on the sign edit screen, try resetting the button placement settings in the mod's config.\
There is a known incompatibility with the Stendhal mod, which replaces the sign edit screen instead of modifying it.