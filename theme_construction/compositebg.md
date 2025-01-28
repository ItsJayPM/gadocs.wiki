`<compositebg>` is a special tag. It defines the backgrounds that appear in the thumbtray.

## Mandatory Attributes
* `id` The id for your asset. This is NOT used to find assets.
* `name` Your background's name. Type any valid string.
* `enable` If the asset will show up in menus. If you remove assets, it's likely better to set this to 'N' (false) instead of commenting out the element for backwards compatibility. (Available options are 'Y' (true) or 'N' (false))
* `thumb` A filename linking to a support flash bitmap (.png, .jpg..), found in the bg folder.
## Optional Attributes
* `aid` Intended to be a unique integer to represent the asset/action... however GoAnimate tended to get lazy with these, and they are useless for most cases. Was for GoAnimate4Schools censorship and not much else.
* `default` When the theme is loaded in the tray, if set to 'Y' (and provided no other backgrounds conflict), this will be the default background used for the theme. (default is 'F')
## Content
Unlike other elements, contents aren't other parameters, but scene data. This can be copied from the debug tools and movie data. It can contain any asset, so long as they are from the same theme as the one you are making.
## Example
```xml
<compositebg id="cbg_bedroom" name="Bedroom" enable="Y" default="Y" thumb="bedroom.png" is_premium="N" money="0" sharing="0" aid="9065">
	<bg id="cbg_bedroom_BG65" index="0">
		<file>custom.bedroom_bg.swf</file>
	</bg>
	<prop id="PROP124" index="3">
		<file>custom.bedroom_blanket_bed.swf</file>
		<x>434</x>
		<y>251</y>
		<xscale>1</xscale>
		<yscale>1</yscale>
		<face>1</face>
		<rotation>0</rotation>
	</prop>
	<prop id="PROP126" index="2">
		<file>custom.bedroom_lamp.swf</file>
		<x>422</x>
		<y>207</y>
		<xscale>1</xscale>
		<yscale>1</yscale>
		<face>1</face>
		<rotation>0</rotation>
	</prop>
	<prop id="PROP127" index="1">
		<file>custom.bedroom_drawer02.swf</file>
		<x>422.6</x>
		<y>280.7</y>
		<xscale>1</xscale>
		<yscale>1</yscale>
		<face>1</face>
		<rotation>0</rotation>
	</prop>
</compositebg>
```