# Chain Pack RPC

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
| PackedInt | |
| PackedBlob | |
| PackedList | |
| PackedTable | |
| PackedMap | |

#### PackedNull
No data / Zero lenght data

#### PackedInt
LSB is always the right most bit
```
0 ... 127                 |0|x|x|x|x|x|x|x|<-- LSB
128 ... 16383 (2^14-1)    |1|x|x|x|x|x|x|x| |0|x|x|x|x|x|x|x|<-- LSB
2^14 ... 2097151 (2^21-1) |1|x|x|x|x|x|x|x| |1|x|x|x|x|x|x|x| |0|x|x|x|x|x|x|x|<-- LSB
```

#### PackedBlob
| PackedInt | binary data |
|---|---|
| length | data |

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
| PackedValue key 0 | PackedValue value 0 | PackedValue key 1 | PackedValue value 1 | ... | PackedValue key N | PackedValue value N | TERM |
```
### TypeId
| value | TypeName | PackedData format | QVariant afinity | Note |
|---|---|---|---|---|
| 0 | TERM | PackedNull | N/A | Internal type used for the list and map termination |
| 1 | Null | PackedNull | QVariant::Invalid |  |
| 2 | Int | PackedInt | QVariant::Int |  |
| 3 | Double | PackedBlob | QVariant::Double |  |
| 4 | Bool | PackedNull | QVariant::Bool |  |
| 5 | Blob | PackedBlob | QVariant::ByteArray |  |
| 6 | String (utf8) | PackedBlob | QVariant::String |  |
| 7 | List | PackedList | QVariant::List |  |
| 8 | Table | PackedTable | QVariant::List |  |
| 9 | Map | PackedMap | QVariant::Map |  |
| 10 | DateTime | PackedInt | QVariant::DateTime |  |
| Reserved | 11-15 | x | |

#### TypeId

| Value | Name | Packing Format | QVariant type afinity | Note |
|---|---|---|---|---|
| 0 | TERM | Zero lenght data | N/A | Internal type used for the list and map termination |
| 1 | Null | PackedNull |  |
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
| 0 | PackedNull | Null | QVariant::Invalid |
| 1 | PackedInt | Int | QVariant::Int |
| 2 | PackedBlob | Blob | QVariant::ByteArray |
| 3 | PackedList | List | QVariant::List |
| 4 | PackedTable | Table | QVariant::List |
| 5 | PackedMap | Map | QVariant::Map |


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

