# AtsActivityMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
atsActivityMapped := shared.CreateAtsActivityMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
atsActivityMapped := shared.CreateAtsActivityMappedStr(string{/* values here */})
```

### 

```go
atsActivityMapped := shared.CreateAtsActivityMappedNumber(float64{/* values here */})
```

### 

```go
atsActivityMapped := shared.CreateAtsActivityMappedBoolean(bool{/* values here */})
```

### 

```go
atsActivityMapped := shared.CreateAtsActivityMappedArrayOfAtsActivity5([]shared.AtsActivity5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch atsActivityMapped.Type {
	case shared.AtsActivityMappedTypeMapOfAny:
		// atsActivityMapped.MapOfAny is populated
	case shared.AtsActivityMappedTypeStr:
		// atsActivityMapped.Str is populated
	case shared.AtsActivityMappedTypeNumber:
		// atsActivityMapped.Number is populated
	case shared.AtsActivityMappedTypeBoolean:
		// atsActivityMapped.Boolean is populated
	case shared.AtsActivityMappedTypeArrayOfAtsActivity5:
		// atsActivityMapped.ArrayOfAtsActivity5 is populated
}
```
