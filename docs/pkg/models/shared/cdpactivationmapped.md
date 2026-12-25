# CdpActivationMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
cdpActivationMapped := shared.CreateCdpActivationMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
cdpActivationMapped := shared.CreateCdpActivationMappedStr(string{/* values here */})
```

### 

```go
cdpActivationMapped := shared.CreateCdpActivationMappedNumber(float64{/* values here */})
```

### 

```go
cdpActivationMapped := shared.CreateCdpActivationMappedBoolean(bool{/* values here */})
```

### 

```go
cdpActivationMapped := shared.CreateCdpActivationMappedArrayOfCdpActivation5([]shared.CdpActivation5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch cdpActivationMapped.Type {
	case shared.CdpActivationMappedTypeMapOfAny:
		// cdpActivationMapped.MapOfAny is populated
	case shared.CdpActivationMappedTypeStr:
		// cdpActivationMapped.Str is populated
	case shared.CdpActivationMappedTypeNumber:
		// cdpActivationMapped.Number is populated
	case shared.CdpActivationMappedTypeBoolean:
		// cdpActivationMapped.Boolean is populated
	case shared.CdpActivationMappedTypeArrayOfCdpActivation5:
		// cdpActivationMapped.ArrayOfCdpActivation5 is populated
}
```
