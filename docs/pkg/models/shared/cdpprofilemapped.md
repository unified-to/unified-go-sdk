# CdpProfileMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
cdpProfileMapped := shared.CreateCdpProfileMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
cdpProfileMapped := shared.CreateCdpProfileMappedStr(string{/* values here */})
```

### 

```go
cdpProfileMapped := shared.CreateCdpProfileMappedNumber(float64{/* values here */})
```

### 

```go
cdpProfileMapped := shared.CreateCdpProfileMappedBoolean(bool{/* values here */})
```

### 

```go
cdpProfileMapped := shared.CreateCdpProfileMappedArrayOfCdpProfile5([]shared.CdpProfile5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch cdpProfileMapped.Type {
	case shared.CdpProfileMappedTypeMapOfAny:
		// cdpProfileMapped.MapOfAny is populated
	case shared.CdpProfileMappedTypeStr:
		// cdpProfileMapped.Str is populated
	case shared.CdpProfileMappedTypeNumber:
		// cdpProfileMapped.Number is populated
	case shared.CdpProfileMappedTypeBoolean:
		// cdpProfileMapped.Boolean is populated
	case shared.CdpProfileMappedTypeArrayOfCdpProfile5:
		// cdpProfileMapped.ArrayOfCdpProfile5 is populated
}
```
