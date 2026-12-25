# HealthcareCoverageMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
healthcareCoverageMapped := shared.CreateHealthcareCoverageMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
healthcareCoverageMapped := shared.CreateHealthcareCoverageMappedStr(string{/* values here */})
```

### 

```go
healthcareCoverageMapped := shared.CreateHealthcareCoverageMappedNumber(float64{/* values here */})
```

### 

```go
healthcareCoverageMapped := shared.CreateHealthcareCoverageMappedBoolean(bool{/* values here */})
```

### 

```go
healthcareCoverageMapped := shared.CreateHealthcareCoverageMappedArrayOfHealthcareCoverage5([]shared.HealthcareCoverage5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareCoverageMapped.Type {
	case shared.HealthcareCoverageMappedTypeMapOfAny:
		// healthcareCoverageMapped.MapOfAny is populated
	case shared.HealthcareCoverageMappedTypeStr:
		// healthcareCoverageMapped.Str is populated
	case shared.HealthcareCoverageMappedTypeNumber:
		// healthcareCoverageMapped.Number is populated
	case shared.HealthcareCoverageMappedTypeBoolean:
		// healthcareCoverageMapped.Boolean is populated
	case shared.HealthcareCoverageMappedTypeArrayOfHealthcareCoverage5:
		// healthcareCoverageMapped.ArrayOfHealthcareCoverage5 is populated
}
```
