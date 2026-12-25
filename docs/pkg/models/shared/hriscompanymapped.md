# HrisCompanyMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
hrisCompanyMapped := shared.CreateHrisCompanyMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
hrisCompanyMapped := shared.CreateHrisCompanyMappedStr(string{/* values here */})
```

### 

```go
hrisCompanyMapped := shared.CreateHrisCompanyMappedNumber(float64{/* values here */})
```

### 

```go
hrisCompanyMapped := shared.CreateHrisCompanyMappedBoolean(bool{/* values here */})
```

### 

```go
hrisCompanyMapped := shared.CreateHrisCompanyMappedArrayOfHrisCompany5([]shared.HrisCompany5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisCompanyMapped.Type {
	case shared.HrisCompanyMappedTypeMapOfAny:
		// hrisCompanyMapped.MapOfAny is populated
	case shared.HrisCompanyMappedTypeStr:
		// hrisCompanyMapped.Str is populated
	case shared.HrisCompanyMappedTypeNumber:
		// hrisCompanyMapped.Number is populated
	case shared.HrisCompanyMappedTypeBoolean:
		// hrisCompanyMapped.Boolean is populated
	case shared.HrisCompanyMappedTypeArrayOfHrisCompany5:
		// hrisCompanyMapped.ArrayOfHrisCompany5 is populated
}
```
