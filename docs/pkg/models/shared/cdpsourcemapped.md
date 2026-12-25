# CdpSourceMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
cdpSourceMapped := shared.CreateCdpSourceMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
cdpSourceMapped := shared.CreateCdpSourceMappedStr(string{/* values here */})
```

### 

```go
cdpSourceMapped := shared.CreateCdpSourceMappedNumber(float64{/* values here */})
```

### 

```go
cdpSourceMapped := shared.CreateCdpSourceMappedBoolean(bool{/* values here */})
```

### 

```go
cdpSourceMapped := shared.CreateCdpSourceMappedArrayOfCdpSource5([]shared.CdpSource5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch cdpSourceMapped.Type {
	case shared.CdpSourceMappedTypeMapOfAny:
		// cdpSourceMapped.MapOfAny is populated
	case shared.CdpSourceMappedTypeStr:
		// cdpSourceMapped.Str is populated
	case shared.CdpSourceMappedTypeNumber:
		// cdpSourceMapped.Number is populated
	case shared.CdpSourceMappedTypeBoolean:
		// cdpSourceMapped.Boolean is populated
	case shared.CdpSourceMappedTypeArrayOfCdpSource5:
		// cdpSourceMapped.ArrayOfCdpSource5 is populated
}
```
