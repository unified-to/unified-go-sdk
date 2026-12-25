# HealthcareProcedureMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
healthcareProcedureMapped := shared.CreateHealthcareProcedureMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
healthcareProcedureMapped := shared.CreateHealthcareProcedureMappedStr(string{/* values here */})
```

### 

```go
healthcareProcedureMapped := shared.CreateHealthcareProcedureMappedNumber(float64{/* values here */})
```

### 

```go
healthcareProcedureMapped := shared.CreateHealthcareProcedureMappedBoolean(bool{/* values here */})
```

### 

```go
healthcareProcedureMapped := shared.CreateHealthcareProcedureMappedArrayOfHealthcareProcedure5([]shared.HealthcareProcedure5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareProcedureMapped.Type {
	case shared.HealthcareProcedureMappedTypeMapOfAny:
		// healthcareProcedureMapped.MapOfAny is populated
	case shared.HealthcareProcedureMappedTypeStr:
		// healthcareProcedureMapped.Str is populated
	case shared.HealthcareProcedureMappedTypeNumber:
		// healthcareProcedureMapped.Number is populated
	case shared.HealthcareProcedureMappedTypeBoolean:
		// healthcareProcedureMapped.Boolean is populated
	case shared.HealthcareProcedureMappedTypeArrayOfHealthcareProcedure5:
		// healthcareProcedureMapped.ArrayOfHealthcareProcedure5 is populated
}
```
