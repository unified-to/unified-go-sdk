# AtsStatusMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
atsStatusMapped := shared.CreateAtsStatusMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
atsStatusMapped := shared.CreateAtsStatusMappedStr(string{/* values here */})
```

### 

```go
atsStatusMapped := shared.CreateAtsStatusMappedNumber(float64{/* values here */})
```

### 

```go
atsStatusMapped := shared.CreateAtsStatusMappedBoolean(bool{/* values here */})
```

### 

```go
atsStatusMapped := shared.CreateAtsStatusMappedArrayOfAtsStatus5([]shared.AtsStatus5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch atsStatusMapped.Type {
	case shared.AtsStatusMappedTypeMapOfAny:
		// atsStatusMapped.MapOfAny is populated
	case shared.AtsStatusMappedTypeStr:
		// atsStatusMapped.Str is populated
	case shared.AtsStatusMappedTypeNumber:
		// atsStatusMapped.Number is populated
	case shared.AtsStatusMappedTypeBoolean:
		// atsStatusMapped.Boolean is populated
	case shared.AtsStatusMappedTypeArrayOfAtsStatus5:
		// atsStatusMapped.ArrayOfAtsStatus5 is populated
}
```
