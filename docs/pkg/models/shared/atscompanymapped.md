# AtsCompanyMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
atsCompanyMapped := shared.CreateAtsCompanyMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
atsCompanyMapped := shared.CreateAtsCompanyMappedStr(string{/* values here */})
```

### 

```go
atsCompanyMapped := shared.CreateAtsCompanyMappedNumber(float64{/* values here */})
```

### 

```go
atsCompanyMapped := shared.CreateAtsCompanyMappedBoolean(bool{/* values here */})
```

### 

```go
atsCompanyMapped := shared.CreateAtsCompanyMappedArrayOfAtsCompany5([]shared.AtsCompany5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch atsCompanyMapped.Type {
	case shared.AtsCompanyMappedTypeMapOfAny:
		// atsCompanyMapped.MapOfAny is populated
	case shared.AtsCompanyMappedTypeStr:
		// atsCompanyMapped.Str is populated
	case shared.AtsCompanyMappedTypeNumber:
		// atsCompanyMapped.Number is populated
	case shared.AtsCompanyMappedTypeBoolean:
		// atsCompanyMapped.Boolean is populated
	case shared.AtsCompanyMappedTypeArrayOfAtsCompany5:
		// atsCompanyMapped.ArrayOfAtsCompany5 is populated
}
```
