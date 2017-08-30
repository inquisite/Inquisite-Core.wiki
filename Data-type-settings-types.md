Settings have an underlying data type – the form of the stored value – corresponding to Neo4j/Cypher types. These are:

* Text
* Integer (Neo4j actually has only a single numeric type for ints and floats, but we distinguish at the application level)
* Float 
* Boolean
* Lists

List may be of any of the other types (Text, Integer, Float, Boolean)

For each underlying type there are options:

### Text
* _render_ : suggested way to render setting in a UI. Valid values are: _field_ [text input], _select_ [
drop-down list; the _options_ option is always present when this is set]. Default is _field_.
* _options_ : a list of values to present in a drop-down list for this text setting
* _min_ : the minimum length of input allowed. Default is 0.
* _max_ : the maximum length of input allowed. Default is 65535.

### Integer
* _render_ : suggested way to render setting in a UI. Valid values are: _field_ [text input], _select_ [
drop-down list; the _options_ option is always present when this is set]. Default is _field_.
* _options_ : a list of values to present in a drop-down list for this text setting
* _min_ : the minimum value allowed. Default is 0.
* _max_ : the maximum value allowed. Default is unbounded.

### Float
* _render_ : suggested way to render setting in a UI. Valid values are: _field_ [text input], _select_ [
drop-down list; the _options_ option is always present when this is set]. Default is _field_.
* _options_ : a list of values to present in a drop-down list for this text setting
* _min_ : the minimum value allowed. Default is 0.
* _max_ : the maximum value allowed. Default is unbounded.

### Boolean