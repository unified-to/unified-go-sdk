# HealthcareMedicationMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
healthcareMedicationMapped := shared.CreateHealthcareMedicationMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
healthcareMedicationMapped := shared.CreateHealthcareMedicationMappedStr(string{/* values here */})
```

### 

```go
healthcareMedicationMapped := shared.CreateHealthcareMedicationMappedNumber(float64{/* values here */})
```

### 

```go
healthcareMedicationMapped := shared.CreateHealthcareMedicationMappedBoolean(bool{/* values here */})
```

### 

```go
healthcareMedicationMapped := shared.CreateHealthcareMedicationMappedArrayOfHealthcareMedication5([]shared.HealthcareMedication5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareMedicationMapped.Type {
	case shared.HealthcareMedicationMappedTypeMapOfAny:
		// healthcareMedicationMapped.MapOfAny is populated
	case shared.HealthcareMedicationMappedTypeStr:
		// healthcareMedicationMapped.Str is populated
	case shared.HealthcareMedicationMappedTypeNumber:
		// healthcareMedicationMapped.Number is populated
	case shared.HealthcareMedicationMappedTypeBoolean:
		// healthcareMedicationMapped.Boolean is populated
	case shared.HealthcareMedicationMappedTypeArrayOfHealthcareMedication5:
		// healthcareMedicationMapped.ArrayOfHealthcareMedication5 is populated
}
```
