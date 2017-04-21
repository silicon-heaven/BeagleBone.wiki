# ChainPack RPC

## Serialization
### PackedValue
| uint8_t | binary blob |
|---|---|
| TypeInfo | PackedData |
### TypeInfo
```
|x|xxxxxxx|
 | ------- 
 |    +---------- TypeId
 +--------------- ChainBit
```
*TypeId* - integer number of value 0 .. 127
*ChainBit* - tells that there is a PackedValue directly after TypeInfo and it contains MetaData for this TypeId

### PackedData formats
| Name | Note |
|---|---|
| PackedNull | |
| PackedUInt | |
| PackedInt | Same as PackedUInt but value is rotated one bit left and sign is stored in LSB |
| PackedDouble | |
| PackedBlob | |
| PackedKeyVal | |
| PackedList | |
| PackedTable | |
| PackedMap | |

#### PackedNull
No data / Zero lenght data

#### PackedUInt
MSB is most significant byte
```
0 ... 127                 |0|x|x|x|x|x|x|x|<-- MSB
128 ... 16383 (2^14-1)    |1|x|x|x|x|x|x|x| |0|x|x|x|x|x|x|x|<-- MSB
2^14 ... 2097151 (2^21-1) |1|x|x|x|x|x|x|x| |1|x|x|x|x|x|x|x| |0|x|x|x|x|x|x|x|<-- MSB
```
#### PackedInt
LSB is always the right most bit
```
+/- 0 ... 63                  |0|s|x|x|x|x|x|x|<-- MSB
+/- 64 ... 8191 (2^13-1)      |1|s|x|x|x|x|x|x| |0|x|x|x|x|x|x|x|<-- MSB
+/- 8192 ... 1048575 (2^20-1) |1|s|x|x|x|x|x|x| |1|x|x|x|x|x|x|x| |0|x|x|x|x|x|x|x|<-- MSB
```
#### PackedDouble
like PackedUInt of size 64

#### PackedBlob
| PackedUInt | binary data |
|---|---|
| length | data |

#### PackedKeyVal
| PackedBlob | PackedValue |
|---|---|
| key | val |

#### PackedList
```
| PackedValue 0 | PackedValue 1 | ... | PackedValue N-1 | TERM |
```
#### PackedTable
```
| TypeInfo | PackedData 0 | PackedData 1 | ... | PackedData N-1 | TERM |

```
#### PackedMap
```
| PackedKeyVal 0 | PackedKeyVal 1 | ... | PackedKeyVal N | TERM |
```
### TypeId
| value | TypeName | PackedData format | QVariant afinity | Note |
|---|---|---|---|---|
| 0 | TERM | PackedNull | N/A | Internal type used for the list and map termination |
| 1 | Null | PackedNull | QVariant::Invalid |  |
| 2 | UInt | PackedUInt | QVariant::UInt |  |
| 3 | Int | PackedInt | QVariant::Int |  |
| 4 | Double | PackedDouble | QVariant::Double |  |
| 5 | Bool | PackedUInt | QVariant::Bool | for bool values in Table, single bool value can be packed as True or False |
| 6 | Blob | PackedBlob | QVariant::ByteArray |  |
| 7 | String (utf8) | PackedBlob | QVariant::String |  |
| 8 | List | PackedList | QVariant::List |  |
| 9 | Table | PackedTable | QVariant::List |  |
| 10 | Map | PackedMap | QVariant::Map |  |
| 11 | DateTime | PackedBlob | QVariant::DateTime | yyyy-MM-ddThh:mm:ss[.zzz][+xx] |
| 12 | True | PackedNull | QVariant::Bool | |
| 13 | False | PackedNull | QVariant::Bool | |
| 14 | MetaTypeId | PackedInt | | ID of meta data chained to TypeId, can be chained with MetaTypeNameSpaceId or MetaTypeNameSpaceName |
| 15 | MetaTypeName | PackedBlob | | Name of meta data chained to TypeId, can be chained with MetaTypeNameSpaceId or MetaTypeNameSpaceName |
| 16 | MetaTypeNameSpaceId | PackedInt | | Name space ID of meta data chained to TypeId |
| 17 | MetaTypeNameSpaceName | PackedBlob | | Name space name of meta data chained to TypeId |
| 18-63 | reserved | | |  |
| 64-127 | TinyUInt | PackedNull | QVariant::Int | unsigned int, values 0-63 |

## RPC
ChainPack RPC is relaxed form of JSON RPC, for example jsonrpc key is not required

MetaTypeNameSpaceId == 0 or unspecified is reserved for ChainPack RPC

| Value | MetaTypeId | Supported TypeId | Note |
|---|---|---|---|
| 0 | Id | UInt | MUST be the first item in Request or Response |
| 1 | Request | List | Id, Method [, Params]  |
| 2 | Response | List | Id, (Result &#124; Error) |
| 3 | Notify | List | Method [, Params] |
| 4 | Method | Blob |  |
| 5 | Params | any | |
| 6 | Result | any | |
| 7 | Error | List  | (ErrorCode &#124; ErrorMessage)[, ErrorData] |
| 8 | ErrorCode | UInt  |  |
| 9 | ErrorMessage | Blob  |  |
| 10 | ErrorData | any | |

### Text representation
* `type[metatype](value)` where `metatype` is again of form `type[metatype](value)`

#### Examples
* JSON `[10, "foo", 12.3]`
* ChainPack `List(Int(10), Blob("foo"), Double(12.3))`

* JSON `{"id":10, "method":"foo", "params":123}`
* ChainPack `Map(id, Int(10), method, Blob("foo"), "params", Int(123))`

### JSON Examples
#### MessagePack example
JSON `{"compact":true,"schema":0}` 27 bytes

MessagePack 18 bytes

ChainPack `|Map|7|'c'|'o'|'m'|'p'|'a'|'c'|'t'|True|6|'s'|'c'|'h'|'e'|'m'|'a'|TinyUInt(0)|TERM|` 19 bytes

### RPC Examples
#### Simple request
`foo(123)` with request Id == 10

basicaly it is packed as JSON `{"id":10, "method":"foo", "params":123}`

It is packed as the List in the ChainPack `[10, "foo", 123]`

`List(Int(10), Blob("foo"), Int(123))`

`|List|TinyUInt(10)|Blob|3|'f'|'o'|'o'|UInt|123|TERM|`

the metatype info is inserted to this plain data representation using TypeInfo chaining

`List[MetaTypeId(1)](Int[MetaTypeId(0)](10), Blob[MetaTypeId(4)]("foo"), Int[MetaTypeId(5)](123))` 

or short form 

`List[MetaTypeId(1)]([MetaTypeId(0)]10, [MetaTypeId(4)]"foo", [MetaTypeId(5)]123)`

`|List|MetaTypeId|Request|UInt|MetatTypeId|Id|10|Blob|MetaTypeId|Method|3|'f'|'o'|'o'|Int|MetaTypeId|Params|123|TERM`
