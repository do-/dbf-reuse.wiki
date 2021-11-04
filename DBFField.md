This page is part of developer, not user documentaion. To operate on .dbf files use [DBFReader](DBFReader) or [DBFWriter](DBFWriter).

DBFField is the class representing meta information about a single field of a .dbf file. Instances of this class are stored in the `fields` array in [DBFHeader](DBFHeader).

# Properties
|Name|Type|Description|Note|
|-|-|-|-|
|`_src`|Buffer|Source|Slice of raw .dbf header|
|`name`|String|Field name|From the beginning of `_src` to first zero byte, decoded as `ascii`|
|`type`|String|Field type: `C`, `N` or `D`|1 byte at offset 11|
|`size`|Number|Field size, in bytes|1 byte int at offset 16|
|`prec`|Number|Numeric precision|1 byte int at offset 17|
|`_pos.from`|Number|Position of the 1st byte **of** the field in the record|For 1st field, `_pos.from == 1`, because of the 1 byte deletion marker|
|`_pos.to`|Number|Position of the 1st byte **after** that field|`_pos.to = _pos.from + size`|
|`_null_if_blank`|Number|Position of the byte to detect `null` value|first one for the `C` type (left aligned); last one otherwise|
|`_decoder`|Buffer => string|A mapper for decoding bytes to text|
|`_encoder`|string => Buffer|A mapper for encoding text to bytes|

# Methods
## Reading data: `get_value`
Parameters:
|Name|Type|Description|
|-|-|-|
|`buffer`|Buffer|Portion of file in progress of parsing|
|`pos`|Number|Start of the current record in `buffer`|

Return value: `null` or `string` corresponding to the current field of the record starting with `pos` in `buffer`.

Basically, in any case this is the `buffer` segment between `pos + _pos.from` and (not including) `pos + _pos.to`.

For some details, see below.

### detecting `null` values

.dbf is a fixed width text format where null values are represented by sequences of only space characters (0x20). For the types supported in `dbf-reuse`:

|Name|Property|Condition|
|-|-|-|
|C|Left aligned, right padded|null, if the first char is blank|
|N|Right aligned, left padded|null, if the last char is blank|
|D|Exactly 8 bytes, all filled or all blank|null, if any char is blank|

In any case, the nullness is detected by comparing one byte at known position `pos + _pos.from + _null_if_blank` with the constant `0x20`, without allocating any extra objects.

### reading `D`ates

Date values are stored in .dbf as `YYYYMMDD` and extracted by `dbf-reuse` as `YYYY-MM-DD`. `getValue` clones the template Buffer `ZERO_ISO_DATE` containing `0000-00-00`, copies there 3 fragments and returns it, converted to `ascii` String. So, for each `D` value, there is only one Buffer and one String allocation.

### reading `C`haracter and `N`umeric data

In .dbf, numbers are stored as text, so `C` and `N` fields are read in a similar manner:
* the buffer slice is decoded to a string
* that string is given out, `trim`med.

The difference is, `N` fields are always decoded as `ascii`: so this more of a boxing, without real decoding.

#### Encodings support

For `C` fields, normally, `iconv-lite` decoder is used, with the code page guessed from the 29th header byte. Or explicitly set with the `encoding` option.

Finally, the user might provide his own custom `decoder` function: in this case, it can return not only strings, but whatever the developer wants: for example, Buffers (identity transition). For any value calculated, the `.trim ()` method will be called, if present.

## Writing data: `set_value`
Parameters:
|Name|Type|Description|
|-|-|-|
|`buffer`|Buffer|The byte sequence representing a record to be appended to the .dbf file|
|`value`|any|The javaScript value to be written in the current field|

Return value: none.

Here, the `buffer` segment between `_pos.from` and (not including) `_pos.to`, initialized with blank spaces (0x20), is filled with the supplied value.

### `null` vs not null values

`null` and `undefined` constants are silently skipped, so the range just stays blank.

Each of other values is:
* converted to String (if not yet) with some consistency checks;
* then translated to Buffer;
* which content is then [copied](https://nodejs.org/docs/latest/api/buffer.html#bufcopytarget-targetstart-sourcestart-sourceend) to the `buffer` provided.

Right alignning of numbers is done by adjusting the `copy`'s `targetStart` for the right boundary to match: bytes to the left from `targetStart` keep their initial 0x20 value.

The encoding used in String to Buffer translation is determined as [described](#encodings-support) above. To avoid the use of `iconv-lite`, a custom `encoder` mapping function may be provided.

### `C`haracter fields

For `C` typed fields, any value supplied is only converted `.toString ()`.

### `D`ate fields

For `D` typed fields, 3 types of values are allowed:
* `YYYY-MM-DD` strings
* `Date` objects
* integer numbers - from which, `Date` objects are constructed.

Any other value supplied cause an error with message `Invalid data for column ${this.name}: ${value}`.

### `N`umber fields

Two kinds of `N` typed fields are considered: integer and fractional. They are treated as follows:

|Precision|Reading|Writing|
|-|-|-|
|== 0|`parseInt`|`toString`|
|> 0|`parseFloat`|`toFixed`|

In any case, a `NaN` cause an error with message `Invalid data for column ${this.name}: ${value}`.
