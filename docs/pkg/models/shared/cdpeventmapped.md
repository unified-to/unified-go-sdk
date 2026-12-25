# CdpEventMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
cdpEventMapped := shared.CreateCdpEventMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
cdpEventMapped := shared.CreateCdpEventMappedStr(string{/* values here */})
```

### 

```go
cdpEventMapped := shared.CreateCdpEventMappedNumber(float64{/* values here */})
```

### 

```go
cdpEventMapped := shared.CreateCdpEventMappedBoolean(bool{/* values here */})
```

### 

```go
cdpEventMapped := shared.CreateCdpEventMappedArrayOfCdpEvent5([]shared.CdpEvent5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch cdpEventMapped.Type {
	case shared.CdpEventMappedTypeMapOfAny:
		// cdpEventMapped.MapOfAny is populated
	case shared.CdpEventMappedTypeStr:
		// cdpEventMapped.Str is populated
	case shared.CdpEventMappedTypeNumber:
		// cdpEventMapped.Number is populated
	case shared.CdpEventMappedTypeBoolean:
		// cdpEventMapped.Boolean is populated
	case shared.CdpEventMappedTypeArrayOfCdpEvent5:
		// cdpEventMapped.ArrayOfCdpEvent5 is populated
}
```
