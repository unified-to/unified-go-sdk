# HealthcareDocumentMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
healthcareDocumentMapped := shared.CreateHealthcareDocumentMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
healthcareDocumentMapped := shared.CreateHealthcareDocumentMappedStr(string{/* values here */})
```

### 

```go
healthcareDocumentMapped := shared.CreateHealthcareDocumentMappedNumber(float64{/* values here */})
```

### 

```go
healthcareDocumentMapped := shared.CreateHealthcareDocumentMappedBoolean(bool{/* values here */})
```

### 

```go
healthcareDocumentMapped := shared.CreateHealthcareDocumentMappedArrayOfHealthcareDocument5([]shared.HealthcareDocument5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareDocumentMapped.Type {
	case shared.HealthcareDocumentMappedTypeMapOfAny:
		// healthcareDocumentMapped.MapOfAny is populated
	case shared.HealthcareDocumentMappedTypeStr:
		// healthcareDocumentMapped.Str is populated
	case shared.HealthcareDocumentMappedTypeNumber:
		// healthcareDocumentMapped.Number is populated
	case shared.HealthcareDocumentMappedTypeBoolean:
		// healthcareDocumentMapped.Boolean is populated
	case shared.HealthcareDocumentMappedTypeArrayOfHealthcareDocument5:
		// healthcareDocumentMapped.ArrayOfHealthcareDocument5 is populated
}
```
