# Silicon Heaven RPC 

## Serialization
### Packed value
| PackedInt | binary data |
|---|---|
| type | data |
### Type
Type is integer number in `PackedInt` format, bits 2-0 have special meaning, we call them `PackingFormat`. 

| bits N-3 | bits 2-0 |
|---|---|
| Type ID | PackingFormat |

 
#### PackingFormat
Packing schema allows us to skip/deserialize values of unknown type.

| Value | Name | TypeID afinity | QVariant type afinity |
|---|---|---|---|
| 0 | PackedNull | Null | QVariant::Invalid |
| 1 | PackedInt | Int | QVariant::Int |
| 2 | PackedBlob | Blob | QVariant::ByteArray |
| 3 | PackedList | List | QVariant::List |
| 4 | PackedTable | Table | QVariant::List |
| 5 | PackedMap | Map | QVariant::Map |

##### PackedNull
No data after Type
##### PackedInt
```
0 ... 127                 |0|x|x|x|x|x|x|x|
128 ... 16383 (2^14-1)    |1|x|x|x|x|x|x|x| |0|x|x|x|x|x|x|x|
2^14 ... 2097151 (2^21-1) |1|x|x|x|x|x|x|x| |1|x|x|x|x|x|x|x| |0|x|x|x|x|x|x|x|
```

##### PackedBlob
| PackedInt | binary data |
|---|---|
| length | data |

##### PackedList
```
| packed value 0 | packed value 1 | ... | packed value N-1 | TERM |
```
##### PackedTable
```
| Data Type PackedInt | value data 0 | value data 1 | ... | value data N-1 | TERM |
```
##### PackedMap
```
| String key 0 | packed value 0 | key 1 | packed value 1 | ... | key N | packed value N | TERM |
```

### Types
#### Basic 0-15
| TypeName | TypeID | Supported PackingFormat | Note |
|---|---|---|---|
| TERM | 0 | PackedNull | Internal type used for the list and map termination |
| Null | 1 | PackedNull |  |
| Int | 2 | PackedInt | |
| Double | 3 | PackedBlob | |
| Bool | 4 | PackedNull | |
| Blob | 5 | PackedBlob | |
| String (utf8) | 6 | PackedBlob | |
| List | 7 | PackedList | |
| Table | 8 | PackedTable | |
| Map | 9 | PackedMap | |
| DateTime | 10 | PackedBlob | |
| Reserved | 11-15 | x | |

#### RPC 16-127
| Type | TypeID | Supported PackingFormat | Note |
|---|---|---|---|
| Request | 16 | PackedList |  |
| Response | 17| PackedList |  |
| Notify | 18 | PackedList |  |
| Id | 19 | PackedInt |  |
| Method | 20 | PackedBlob |  |
| Params | 21 | any | Depending on packing format see [PackingFormat](#packingformat)  |
| Result | 22 | any | Depending on packing format see [PackingFormat](#packingformat) |
| Error | 23 | PackedList  |  |
| ErrorCode | 24 | PackedInt  |  |
| ErrorMessage | 25 | PackedBlob  |  |
| ErrorData | 26 | any | Depending on packing format see [PackingFormat](#packingformat) |

#### Reserved 128 - 1023
#### User 1024 - 2047
TypeID >= 2048 needs at least 3 bytes  in PackedInt format. 

