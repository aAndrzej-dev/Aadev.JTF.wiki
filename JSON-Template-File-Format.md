## Main File
> Main file is a file which contains structure of template.

**JSON Properties:**
* `name` (string): The display name of template.
* `type` (string): The of the file. Must be "main".
* `version` (int): Version of the JTF. Current version is 2.
* `description` (string): Optional. Description of the template.
* `valuesDictionaryFile` (string): Optional. Relative path to the [custom source dictionary file](#Custom-Source-Dictionary-File).
* `root` (block) or `roots` (array): The root [JtNodes](#JtNode) of the template.

## Custom Source Dictionary File
## Custom Source Declaration File


## JtNode
> Template element containing information about one JSON Token.

**JSON Properties:**
* `base` (string): Optional. The node source or node source reference of the base of the node. 
* `name` (string): The name used as token name in JSON file. Is null when it is array prefab.
* `type` (string or int): The type of the node. One of the [JtNode Types](#JtNode-Types). Null when the base is not null.
* `description` (string): Optional. Description of the node.
* `required` (bool): If the value is true, the token will be always present in JSON file, otherwise the token will be present when the value is not default.
* `displayName` (string): Display name of the node.
* `id` (string): Unique identifier used in conditions and direct sources.
* `condition` (string): A condition for displaying node.

## JtNode Types
* `unknown` (0): Unknown node type (Shouldn't be used).
* `bool` (1): Bool node type. Values: `true`, `false` 
* `byte` (2): Byte node type. Values: integers between `0` and `255`
* `short` (3): Short node type. Values: integers between `-32 768` and `32 767`
* `int` (4): Int node type. Values: integers between `-2 147 483 648` and `2 147 483 647`
* `long` (5): Long node type. Values: integers between `-9 223 372 036 854 775 808` and `9 223 372 036 854 775 807`
* `float` (6): Float node type. Values: single precision floating points.
* `double` (7): Double node type. Values: double precision floating points.
* `string` (8): String node type.
* `block` (9): Block node type.
* `array` (10): Array node type.

## JtContainer Node
**Inherit form [JtNode](#JtNode)**

**JSON Properties:**
* `disableCollapse`: Optional. When true, the container is always expanded.
* `jsonType`: Optional. When `array` the JSON Token is array, when `block` the JSON Token is object. Default is the same as `displayType` (when the node is [JtArray](#JtArray-Node)the value is `array`, when then node is [JtBlock](#JtBlock-Node)the value is `block`).


## JtValue Node
**Inherit form [JtNode](#JtNode)**

**JSON Properties:**
* `constant` (bool): Optional. When true the JSON token have the `default` value and it is unchangeable. Default is false. 
* `forceSuggestions` (bool): Optional. When true, the only allowed values are form suggestions.
* `suggestions` (array or string): Optional. The [JtSuggestionCollection](#JtSuggestionCollection)or [reference](#JtSourceReference) to it.
* `default` (depend on the inheriting node): Optional. The default value of JSON token. In string node default is empty, in number node default is `0`


## JtBool Node
**Inherit form [JtNode](#JtNode)**

**JSON Properties:**
* `default` (bool): Optional. Default value of the JSON token. Default is false.
* `constant` (bool): Optional. When true the JSON token have the `default` value and it is unchangeable. Default is false. 


## JtByte Node
**Inherit form [JtValue](#JtValue-Node)**

**JSON Properties:**
* `max`: Optional. Maximum value of the JSON token. Default is `255`.
* `min`: Optional. Minimum value of the JSON token. Default is `0`.


## JtShort Node
**Inherit form [JtValue](#JtValue-Node)**

**JSON Properties:**
* `max`: Optional. Maximum value of the JSON token. Default is `32 767`.
* `min`: Optional. Minimum value of the JSON token. Default is `-32 768`.


## JtInt Node
**Inherit form [JtValue](#JtValue-Node)**

**JSON Properties:**
* `max`: Optional. Maximum value of the JSON token. Default is `2 147 483 647`.
* `min`: Optional. Minimum value of the JSON token. Default is `-2 147 483 648`.


## JtLong Node
**Inherit form [JtValue](#JtValue-Node)**

**JSON Properties:**
* `max`: Optional. Maximum value of the JSON token. Default is `9 223 372 036 854 775 807`.
* `min`: Optional. Minimum value of the JSON token. Default is `-9 223 372 036 854 775 808`.


## JtFloat Node
**Inherit form [JtValue](#JtValue-Node)**

**JSON Properties:**
* `max`: Optional. Maximum value of the JSON token. Default is `3.40282346638528859e+38`.
* `min`: Optional. Minimum value of the JSON token. Default is `-3.40282346638528859e+38`.


## JtDouble Node
**Inherit form [JtValue](#JtValue-Node)**

**JSON Properties:**
* `max`: Optional. Maximum value of the JSON token. Default is `1.7976931348623157E+308`.
* `min`: Optional. Minimum value of the JSON token. Default is `-1.7976931348623157E+308`.


## JtString Node
**Inherit form [JtValue](#JtValue-Node)**

**JSON Properties:**
* `maxLength`: Optional. Maximum length of the string value of the JSON token. When it is `-1`, the max length isn't set. Default is `-1`.
* `minLength`: Optional. Minimum length of the string value of the JSON token. Default is `0`.

## JtBlock Node
**Inherit form [JtContainer](#JtContainer-Node)**

**JSON Properties:**
* `children`: A [JtNodeCollection](#JtNodeCollection) or [reference](#JtSourceReference) to it.


## JtArray Node
**Inherit form [JtContainer](#JtContainer-Node)**

**JSON Properties:**
* `prefabs`: A [JtNodeCollection](#JtNodeCollection)or [reference](#JtSourceReference) to it.
* `maxSize`: Maximum size of the array.
* `singleType`: 

## JtSourceReference
## JtNodeCollection
## JtSuggestionCollection