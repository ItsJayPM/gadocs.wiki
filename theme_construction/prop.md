The `<prop>` tag is going to be how you define props in your theme, and though there are many attributes, don't get overwelmed! It's fairly simple once you break it down! The available attributes are as follows:
## Mandatory Attributes
* `id` 
> The id for your asset. This is what will be used to find your file; If this is a single state prop, make sure to add a `.swf`, for props with multiple states, don't include a file ending and refer to the multi-state guide for further instructions.
* `name` 
> Your prop's name. Type whatever you like, so long as it abides by XML standards, it is an allowed value.
* `enable` 
> If the prop will show up in menus. If you remove props, it's likely better to set this to 'N' (false) instead of commenting out the assets for backwards compatibility. (Available options are 'Y' (true) or 'N' (false))
* `holdable` (optional)
>If the prop can be held. Available options are '1' (true) or '0' (false). Default is false.
* `placeable` (optional)
> If the prop can be placed. Available options are '1' (true) or '0' (false). Default is true.
* `wearable` (optional)
> If the prop can be worn. Available options are '1' (true) or '0' (false). Default is false.
* `headable` (optional)
> If the prop can be heads. Available options are '1' (true) or '0' (false). Default is false.
* `facing` (optional)
> Determines which direction the prop spawns. Available options are 'left' and 'right'. Default is left.
* `aid` (optional)
> Intended to be a unique integer to represent the asset/action... however GoAnimate tended to get lazy with these, and they are useless for most cases. Was for GoAnimate4Schools censorship and not much else.
* `handstyle`(optional)
> While this attribute is infact technically optional, if it is a hand prop it should **absolutely** also be present. This specifies what hand pose will be used in the case of it being held, if not specified, the hand will simply disappear on themes compatible with this feature. I believe the acceptable values are 'nochange', 'replace', 'flat', 'stick' and 'gun', though there may be more.
## Example 
```xml
<!-- A prop using many optional attributes -->
<prop id="my_new_prop.swf" name="My New Prop" holdable="0" placeable="1" wearable="1" facing="left" enable="Y" aid="55555"/>
<!-- A prop that uses only necessary attributes -->
<prop id="my_basic_prop.swf" name="My Basic Prop" enable="Y"/>
```