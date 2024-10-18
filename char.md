The `<char>` tag is 100% one of the more difficult tags to master, due to it's use of many child elements, however, if you give it time you will likely find it rather intuitive!
# Defining the root element
## Mandatory Attributes
* `id` The id for your asset. This is what will be used to find your files, however, like multistate props, this references a folder: no file extension should be included.
* `name` Your character's name. Type whatever you like, so long as it abides by XML standards, it is an allowed value.
* `enable` If the character will show up in menus. If you remove characters, it's likely better to set this to 'N' (false) instead of commenting out the assets for backwards compatibility. (Available options are 'Y' (true) or 'N' (false))
* `thumb` Your character's thumbnail. It expects a filename and it will be found with the actions.
* `default` Your character's default action. It expects a filename and it will be found with the actions. (Most characters have their default state as `"standing.swf"`)
* `motion` Your character's default walking action. It expects a filename and it will be found with the actions.
## Optional Attributes
* `facing` Determines which direction the prop spawns. Available options are 'left' and 'right'. Default is left.
* `aid` Intended to be a unique integer to represent the asset/action... however GoAnimate tended to get lazy with these, and they are useless for most cases. Was for GoAnimate4Schools censorship and not much else.
* `handstyle` While this attribute is infact technically optional, if it is a hand prop it should **absolutely** also be present. This specifies what hand pose will be used in the case of it being held, if not specified, the hand will simply disappear on themes compatible with this feature. I believe the acceptable values are 'nochange', 'replace', 'flat', 'stick' and 'gun', though there may be more.
## Example 
```xml
<!-- A character definition, ready to fill with actions! -->
<char id="my_new_char" name="My New Char" thumb="standing.swf" facing="left" default="standing.swf" motion="walk.swf" enable="Y" aid="57239">
</char>
```
# Adding Actions
tba
# Adding Categories
tba
# Adding Facial Expressions
tba
