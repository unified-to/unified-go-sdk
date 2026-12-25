# HealthcareEncounterMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
healthcareEncounterMapped := shared.CreateHealthcareEncounterMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
healthcareEncounterMapped := shared.CreateHealthcareEncounterMappedStr(string{/* values here */})
```

### 

```go
healthcareEncounterMapped := shared.CreateHealthcareEncounterMappedNumber(float64{/* values here */})
```

### 

```go
healthcareEncounterMapped := shared.CreateHealthcareEncounterMappedBoolean(bool{/* values here */})
```

### 

```go
healthcareEncounterMapped := shared.CreateHealthcareEncounterMappedArrayOfHealthcareEncounter5([]shared.HealthcareEncounter5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareEncounterMapped.Type {
	case shared.HealthcareEncounterMappedTypeMapOfAny:
		// healthcareEncounterMapped.MapOfAny is populated
	case shared.HealthcareEncounterMappedTypeStr:
		// healthcareEncounterMapped.Str is populated
	case shared.HealthcareEncounterMappedTypeNumber:
		// healthcareEncounterMapped.Number is populated
	case shared.HealthcareEncounterMappedTypeBoolean:
		// healthcareEncounterMapped.Boolean is populated
	case shared.HealthcareEncounterMappedTypeArrayOfHealthcareEncounter5:
		// healthcareEncounterMapped.ArrayOfHealthcareEncounter5 is populated
}
```
