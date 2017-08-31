Settings have an underlying data type – the form of the stored value – corresponding to Neo4j/Cypher types. These are:

* Text
* Integer (Neo4j actually has only a single numeric type for ints and floats, but we distinguish at the application level)
* Float 
* Boolean
* Lists

List are always composed of text values or other lists.

Each setting will have the following standard options:

* _type_ : the underlying storage type for the setting. Valid values are _text_, _integer_, _float_, _boolean_ or _list_,
* _label_ : the display label for the setting. 
* _description_ : a longer form text description of the settin.

For each underlying type there are type-specific options:

### Text
* _render_ : suggested way to render setting in a UI. Valid values are: _field_ [text input], _select_ [
drop-down list; the _options_ option is always present when this is set]. Default is _field_.
* _options_ : a dictionary of values to present in a drop-down list for this text setting. The dictionary keys should be display labels for the options; values will be used for the selected label.
* _min_ : the minimum length of input allowed. Default is 0.
* _max_ : the maximum length of input allowed. Default is 65535.
* _default_ : a default value for the setting. If _render_ is _select_, then the default value must be present in the _options_ dictionary.

### Integer
* _render_ : suggested way to render setting in a UI. Valid values are: _field_ [text input], _select_ [
drop-down list; the _options_ option is always present when this is set]. Default is _field_.
* _options_ : a dictionary of values to present in a drop-down list for this integer setting. The dictionary keys should be display labels for the options; values will be used for the selected label.
* _min_ : the minimum value allowed. Default is 0.
* _max_ : the maximum value allowed. Default is unbounded.
* _default_ : a default value for the setting. If _render_ is _select_, then the default value must be present in the _options_ dictionary.

### Float
* _render_ : suggested way to render setting in a UI. Valid values are: _field_ [text input], _select_ [
drop-down list; the _options_ option is always present when this is set]. Default is _field_.
* _options_ : a dictionary of values to present in a drop-down list for this float setting. The dictionary keys should be display labels for the options; values will be used for the selected label.
* _min_ : the minimum value allowed. Default is 0.
* _max_ : the maximum value allowed. Default is unbounded.
* _default_ : a default value for the setting. If _render_ is _select_, then the default value must be present in the _options_ dictionary.

### Boolean
* _render_ : suggested way to render setting in a UI. Valid values are: _select_ [drop-down list], _checkbox_ [
a yes/no checkbox]. Default is _select_.
* _options_ : a dictionary of values to present in a drop-down list when _render_ is set to _select_. The dictionary must have exactly two values, 0 for "no" and "1" for yes.
* _default_ : a default value for the setting. Must be either "0" (false/no) or "1" (true/yes)
* _dependency_ : A dictionary of dependency rules for each boolean value. For example:

     { 0: { "show": ["setting_1", "setting_2"], "hide": ["setting_3"] },
       1: { "show": ["setting_3"], "hide": ["setting_1"] } }
     
     will show _setting_1_ and _setting_2_ while hiding _setting_3_ when the boolean is set to "no"; when the boolean is set to "yes" _setting_3_ will be shown, _setting_1_ will be hidden while the state of _setting_2_ will be left unchanged.

### List
* _render_ : suggested way to render setting in a UI. Valid values are: _select_ [
drop-down list], _checkboxes_ [list of checkboxes; only valid for flat single-level lists]. Default is _select_.
* _options_ : a dictionary of values to present in a drop-down list for this text setting. The dictionary keys should be display labels for the options; values will be used for the selected label. Values that are lists will be rendered as sub-lists.
* _min_ : the minimum number of selected items to allow. Default is 0.
* _max_ : the maximum number of selected items to allow. Default is unbounded.
* _default_ : a default value or list of default values for the setting. All default values must be present in the _options_ dictionary.
* _dependency_ : A dictionary of dependency rules for selected values present in the list, similar to the option used for boolean elements except that the top-level values are list values rather than "0" and "1".
