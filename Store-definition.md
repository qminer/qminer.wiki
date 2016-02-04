The schema of QMiner stores must be defined when the store is created. Store schema is passed to QMiner in a form of a JSon object.

### Examples

- [Storing movies, actors and directors](https://github.com/qminer/qminer/blob/master/examples/movies/movies.def)
- [Storing time series data](https://github.com/qminer/qminer/blob/master/examples/timeseries/timeSeries.def)
- [Storing data from Twitter sprinkle feed](https://github.com/qminer/qminer/blob/master/examples/twitter/twitter.def)


### Store Name

Each store is uniquely defined by its ID (number) and name (string). The ID is typically assigned automatically and if that case does not need to be mentioned in the store definition. Store name can be composed by from English letters, numbers, `_` or `$` characters. It can only begin with a character.

Example:

	{
		"name": "Movies",
		"fields": [{ "name": "nameOfField", type: "string" }]
	}

### Fields

Store can have one or more fields. A field is defined by name and type. The names must be unique within the store and must adhere to the same rules as store names. Types define what values the field can hold. 

Example:

	{
		name: "Title",
		type: "string" 
	}

QMiner support the following field types:

- `byte` -- 8bit unsigned integer
- `int` -- integer
- `int16` -- 16-bit integer
- `int64` -- 64-bit integer
- `int_v` -- vector of integers
- `uint16` -- 16bit unsigned integer
- `uint` -- 32bit unsigned integer
- `uint64` -- 64bit unsigned integer (format used for record IDs)
- `string` -- string
- `string_v` -- vector of strings
- `bool` -- boolean
- `float` -- double precision floating point number
- `sfloat` -- single precision floating point number
- `float_pair` -- a pair of floats, useful for storing geo coordinates
- `float_v` -- vector of floats
- `datetime` -- date and time format, stored in a form of milliseconds since 1600
- `num_sp_v` -- sparse vector (same format as used by QMiner JavaScript linear algebra library)
- `bow_sp_v` -- bag-of-words sparse vector
- `blob` -- binary buffer
- `json` -- arbitrary simple javascript object - stored by serializing it to `JSON`

There are several other parameters for fields:

- `primary` -- Field which can be used to identify record. There can be only one primary field in a store. There can be at most one record for each value of the primary field. Currently following fields can be marked as primary: `int`, `uin64`, `string`, `float`, `datetime`. Primary fields of type `string` are also used for record names. Default is `false`.
- `null` --  When set to `true`, `null` is a possible value for a field. Default is `false`.
- `store` -- Defines where to store the field. The default option is `memory`, which stores the values in RAM. Option `cache` stores the values on disk, with a layer of FIFO cache in RAM, storing the most recently used values. Default is `memory`.
- `default` -- Default value for field when not given for a new record. Default is no-default-value.

The following parameters are available only for string fields:

- `codebook` -- Useful when many records have only few different values of this field. If set to `true`, then a separate table of all values is kept, and records only point to this table (replacing variable string field in record serialisation with fixed-length integer). Useful to decrease memory footprint, and faster to update. Default is `false`.
- `shortstring` -- Useful for string shorter then 127 characters. Default is `false`.

Example:

	fields: [
		{ name: "ID", primary: true, type: "string", shortstring: true },
		{ name: "Source", type: "string", codebook: true },
		{ name: "URL", type: "string", store: "cache" },
		{ name: "DateTime", type: "datetime" },
		{ name: "Title", type: "string", store: "cache" },
		{ name: "Body", type: "string", store: "cache" },
		{ name: "Tokens", type: "string_v", store: "cache", null: true },
		{ name: "Vector", type: "num_sp_v", store: "cache", null: true },
	]

### Joins

Stores can have zero or more joins. Joins are defined by:

- `name` -- must be unique within store and must adhere to the same standards as store name.
- `type` -- can be one of the following:
  - **Field** -- can point to zero or one record. Join is implemented as an additional hidden field of type uint64, which can hold the ID of the record it links to.
  - **Index** -- can point to any number of records. Join is implemented using inverted index, where for each record a list (vector) of linked records is kept.
- `store`, from which the linked records are.

Join can also have the following parameters:

- `inverse` -- name of the inverese join from the target store.
- `small` -- boolean flag if values for this join record fit into 32-bit integer (default is **false**). If **true** then index uses smaller data structures internally, thus decreasing memory footprint.

Example:

	joins: [ 
	    { name: "Actor", type: "index", store: "People", inverse : "ActedIn" }, 
	    { name: "Director", type: "field", store: "People", inverse : "Directed" } 
	], 


### Keys

Stores can have zero or more keys. Keys are defined by:

- `field` -- which filed the key is indexing
- `type` -- type of index used for the key, options are:
  - `value` -- records are index using inverted index using full value of the field (no processing). This type supports fields of type `string`, `string_v` and `datetime`.
  - `text` -- records are index using the tokens from the field. Details for initializing tokenizer can be passed separately. This type supports fields of type `string`
  - `location` -- records are as points on a sphere and allow for nearest-neighbour queries. This type supports fields of type `float_pair`
  
Keys can have the following optional parameters

- `name` -- allowing to use different name for the key in search queries. This allows for multiple keys to be put against the same field. Default value is the name of the field.
- `small` -- boolean flag if values for this key fit into 32-bit integer (default is **false**). If **true** then index uses smaller data structures internally, thus decreasing memory footprint.
  
Keys of type `value` or `text` can have the following optional parameters:

- `vocabulary` -- defines the name of the vocabulary used to store the tokens or values. This can be used indicate to several keys to use the same vocabulary, to save on memory.

Keys of type `text` can have the following optional parameters:

- `tokenize` -- defines the tokenizer that is used for tokenizing the values stored in indexed fields. Tokenizer uses same parameters as in [bag-of-words feature extractor](Feature-Extractors#bagofwords). Default is english stopword list and no stemmer.

Example: 
 
	"keys": [ 
	    { field: "Title", type: "value" }, 
	    { field: "Title", name: "TitleTxt", type: "text", vocabulary : "voc_01" }, 
	    { field: "Plot", type: "text", vocabulary : "voc_01" },
	    { field: "Genres", type: "value" }
	] 

### Time window

Stores can have a window, which is used by garbage collector to delete records once they fall out of the time window. Window can be defined by number of records or by time.

Window defined by parameter `window`, its value being the number of records to be kept.

Time window is defined by parameter `timeWindow`, which contains the following parameters:

- `unit` -- defines in which units the window size is specified. Possible values are `second`, `minute`, `hour`, `day`, `week` or `month`
- `duration` -- the size of the time window
- `field` -- name of the `datetime` filed, which defines the time of the record. In case it is not given, the insert time is used in its place.
  
Example:

	timeWindow : { 
		duration : 12,
		unit : "hour",
		field : "DateTime"
	}