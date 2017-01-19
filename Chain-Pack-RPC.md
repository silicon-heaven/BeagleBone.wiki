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
| PackedUnsignedInt | |
| PackedSignedInt | Same as PackedUnsignedInt but value is rotated one bit left and sign is stored in LSB |
| PackedDouble | |
| PackedBlob | |
| PackedList | |
| PackedTable | |
| PackedMap | |

#### PackedNull
No data / Zero lenght data

#### PackedUnsignedInt
LSB is always the right most bit
```
0 ... 127                 |0|x|x|x|x|x|x|x|<-- LSB
128 ... 16383 (2^14-1)    |1|x|x|x|x|x|x|x| |0|x|x|x|x|x|x|x|<-- LSB
2^14 ... 2097151 (2^21-1) |1|x|x|x|x|x|x|x| |1|x|x|x|x|x|x|x| |0|x|x|x|x|x|x|x|<-- LSB
```
#### PackedSignedInt
LSB is always the right most bit
```
+/- 0 ... 63                  |0|x|x|x|x|x|x|s|<-- LSB
+/- 64 ... 8191 (2^13-1)      |1|x|x|x|x|x|x|x| |0|x|x|x|x|x|x|s|<-- LSB
+/- 8192 ... 1048575 (2^20-1) |1|x|x|x|x|x|x|x| |1|x|x|x|x|x|x|x| |0|x|x|x|x|x|x|s|<-- LSB
```
#### PackedDouble
8 bytes blob

#### PackedBlob
| PackedUnsignedInt | binary data |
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
| 2 | UnsignedInt | PackedInt | QVariant::Int |  |
| 3 | SignedInt | PackedSignedInt | QVariant::Int |  |
| 4 | Double | PackedDouble | QVariant::Double |  |
| 5 | Bool | PackedUnsignedInt | QVariant::Bool | int values 0, 1 |
| 6 | Blob | PackedBlob | QVariant::ByteArray |  |
| 7 | String (utf8) | PackedBlob | QVariant::String |  |
| 8 | List | PackedList | QVariant::List |  |
| 9 | Table | PackedTable | QVariant::List |  |
| 10 | Map | PackedMap | QVariant::Map |  |
| 11 | DateTime | PackedInt | QVariant::DateTime |  |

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

