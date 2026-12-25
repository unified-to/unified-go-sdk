# CdpDestinationMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
cdpDestinationMapped := shared.CreateCdpDestinationMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
cdpDestinationMapped := shared.CreateCdpDestinationMappedStr(string{/* values here */})
```

### 

```go
cdpDestinationMapped := shared.CreateCdpDestinationMappedNumber(float64{/* values here */})
```

### 

```go
cdpDestinationMapped := shared.CreateCdpDestinationMappedBoolean(bool{/* values here */})
```

### 

```go
cdpDestinationMapped := shared.CreateCdpDestinationMappedArrayOfCdpDestination5([]shared.CdpDestination5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch cdpDestinationMapped.Type {
	case shared.CdpDestinationMappedTypeMapOfAny:
		// cdpDestinationMapped.MapOfAny is populated
	case shared.CdpDestinationMappedTypeStr:
		// cdpDestinationMapped.Str is populated
	case shared.CdpDestinationMappedTypeNumber:
		// cdpDestinationMapped.Number is populated
	case shared.CdpDestinationMappedTypeBoolean:
		// cdpDestinationMapped.Boolean is populated
	case shared.CdpDestinationMappedTypeArrayOfCdpDestination5:
		// cdpDestinationMapped.ArrayOfCdpDestination5 is populated
}
```
