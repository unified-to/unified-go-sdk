# HealthcareSlotMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
healthcareSlotMapped := shared.CreateHealthcareSlotMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
healthcareSlotMapped := shared.CreateHealthcareSlotMappedStr(string{/* values here */})
```

### 

```go
healthcareSlotMapped := shared.CreateHealthcareSlotMappedNumber(float64{/* values here */})
```

### 

```go
healthcareSlotMapped := shared.CreateHealthcareSlotMappedBoolean(bool{/* values here */})
```

### 

```go
healthcareSlotMapped := shared.CreateHealthcareSlotMappedArrayOfHealthcareSlot5([]shared.HealthcareSlot5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareSlotMapped.Type {
	case shared.HealthcareSlotMappedTypeMapOfAny:
		// healthcareSlotMapped.MapOfAny is populated
	case shared.HealthcareSlotMappedTypeStr:
		// healthcareSlotMapped.Str is populated
	case shared.HealthcareSlotMappedTypeNumber:
		// healthcareSlotMapped.Number is populated
	case shared.HealthcareSlotMappedTypeBoolean:
		// healthcareSlotMapped.Boolean is populated
	case shared.HealthcareSlotMappedTypeArrayOfHealthcareSlot5:
		// healthcareSlotMapped.ArrayOfHealthcareSlot5 is populated
}
```
