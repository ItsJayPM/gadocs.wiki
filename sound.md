The `<sound>` tag lets you define music and sound effects in your theme.

## Mandatory Attributes
* `id` The filename of the sound. Will be found in the theme 'sound' folder.
* `name` The name of the asset. Put in any valid string.
* `downloadtype` For our modern purposes, this value will always be 'progressive'. If you have a swf sound, it will be 'embed', but it's not recommended to do this.
* `subtype` The category it will be sorted into. Valid values are 'bgmusic' or 'soundeffect'.
* `enable` If the asset will show up in menus. If you remove an asset, it's likely better to set this to 'N' (false) instead of commenting out the assets for backwards compatibility. (Available options are 'Y' (true) or 'N' (false))
* `duration` The sound's length in milliseconds. 
## Optional Attributes
* `aid` Intended to be a unique integer to represent the asset/action... however GoAnimate tended to get lazy with these, and they are useless for most cases. Was for GoAnimate4Schools censorship and not much else.
## Example
```xml
<sound id="MySong.mp3" name="My Song" downloadtype="progressive" subtype="bgmusic" duration="35600" enable="Y" aid="6046"/>
```
