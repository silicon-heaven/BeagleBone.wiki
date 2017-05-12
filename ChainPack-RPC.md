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

without meta data: `TypeInfo|PackedValue(meta data)|PackedData|`

with 1 meta data chained object: `TypeInfo|TypeInfo1|PackedData1|PackedData|`

with 2 meta data chained objects: `TypeInfo|TypeInfo1|TypeInfo2|PackedData2|PackedData1|PackedData|`


### PackedData formats
| Name | Note |
|---|---|
| PackedNull | |
| PackedUInt | |
| PackedInt | |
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
raw 8 bytes of double binary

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
```
 0 00000000 TERM
 1 00000001 False
 2 00000010 True
 3 00000011 Null
 4 00000100 UInt
 5 00000101 Int
 6 00000110 Double
 7 00000111 Bool
 8 00001000 Blob
 9 00001001 String
10 00001010 DateTime
11 00001011 List
12 00001100 Table
13 00001101 Map
14 00001110 MetaTypeId
15 00001111 MetaTypeNameSpaceId
16 00010000 MetaTypeName
17 00010001 MetaTypeNameSpaceName
```
| value | TypeName | PackedData format | QVariant afinity | Note |
|---|---|---|---|---|
| 0 | TERM | PackedNull | N/A | Internal type used for the list and map termination |
|  | FALSE | PackedNull | QVariant::Bool | |
|  | TRUE | PackedNull | QVariant::Bool | |
|  | Null | PackedNull | QVariant::Invalid |  |
|  | UInt | PackedUInt | QVariant::UInt |  |
|  | Int | PackedInt | QVariant::Int |  |
|  | Double | PackedDouble | QVariant::Double |  |
|  | Bool | PackedUInt | QVariant::Bool | for bool values in Table, single bool value can be packed as True or False |
|  | Blob | PackedBlob | QVariant::ByteArray |  |
|  | String (utf8) | PackedBlob | QVariant::String |  |
|  | DateTime | PackedInt | QVariant::DateTime | int64_t msecs since epoch |
|  | List | PackedList | QVariant::List |  |
|  | Table | PackedTable | QVariant::List |  |
|  | Map | PackedMap | QVariant::Map |  |
|  | MetaTypeId | PackedUInt | | ID of meta data chained to TypeId, can be chained with MetaTypeNameSpaceId or MetaTypeNameSpaceName |
|  | MetaTypeNameSpaceId | PackedUInt | | Name space ID of meta data chained to TypeId |
|  | MetaTypeName | PackedBlob | | Name of meta data chained to TypeId, can be chained with MetaTypeNameSpaceId or MetaTypeNameSpaceName |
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
