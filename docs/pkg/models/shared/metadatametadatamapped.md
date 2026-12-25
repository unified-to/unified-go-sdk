# MetadataMetadataMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
metadataMetadataMapped := shared.CreateMetadataMetadataMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
metadataMetadataMapped := shared.CreateMetadataMetadataMappedStr(string{/* values here */})
```

### 

```go
metadataMetadataMapped := shared.CreateMetadataMetadataMappedNumber(float64{/* values here */})
```

### 

```go
metadataMetadataMapped := shared.CreateMetadataMetadataMappedBoolean(bool{/* values here */})
```

### 

```go
metadataMetadataMapped := shared.CreateMetadataMetadataMappedArrayOfMetadataMetadata5([]shared.MetadataMetadata5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch metadataMetadataMapped.Type {
	case shared.MetadataMetadataMappedTypeMapOfAny:
		// metadataMetadataMapped.MapOfAny is populated
	case shared.MetadataMetadataMappedTypeStr:
		// metadataMetadataMapped.Str is populated
	case shared.MetadataMetadataMappedTypeNumber:
		// metadataMetadataMapped.Number is populated
	case shared.MetadataMetadataMappedTypeBoolean:
		// metadataMetadataMapped.Boolean is populated
	case shared.MetadataMetadataMappedTypeArrayOfMetadataMetadata5:
		// metadataMetadataMapped.ArrayOfMetadataMetadata5 is populated
}
```
