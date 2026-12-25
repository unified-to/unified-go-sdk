# HealthcareCareplanMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
healthcareCareplanMapped := shared.CreateHealthcareCareplanMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
healthcareCareplanMapped := shared.CreateHealthcareCareplanMappedStr(string{/* values here */})
```

### 

```go
healthcareCareplanMapped := shared.CreateHealthcareCareplanMappedNumber(float64{/* values here */})
```

### 

```go
healthcareCareplanMapped := shared.CreateHealthcareCareplanMappedBoolean(bool{/* values here */})
```

### 

```go
healthcareCareplanMapped := shared.CreateHealthcareCareplanMappedArrayOfHealthcareCareplan5([]shared.HealthcareCareplan5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareCareplanMapped.Type {
	case shared.HealthcareCareplanMappedTypeMapOfAny:
		// healthcareCareplanMapped.MapOfAny is populated
	case shared.HealthcareCareplanMappedTypeStr:
		// healthcareCareplanMapped.Str is populated
	case shared.HealthcareCareplanMappedTypeNumber:
		// healthcareCareplanMapped.Number is populated
	case shared.HealthcareCareplanMappedTypeBoolean:
		// healthcareCareplanMapped.Boolean is populated
	case shared.HealthcareCareplanMappedTypeArrayOfHealthcareCareplan5:
		// healthcareCareplanMapped.ArrayOfHealthcareCareplan5 is populated
}
```
