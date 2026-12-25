# HrisTaxwithholdingMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
hrisTaxwithholdingMapped := shared.CreateHrisTaxwithholdingMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
hrisTaxwithholdingMapped := shared.CreateHrisTaxwithholdingMappedStr(string{/* values here */})
```

### 

```go
hrisTaxwithholdingMapped := shared.CreateHrisTaxwithholdingMappedNumber(float64{/* values here */})
```

### 

```go
hrisTaxwithholdingMapped := shared.CreateHrisTaxwithholdingMappedBoolean(bool{/* values here */})
```

### 

```go
hrisTaxwithholdingMapped := shared.CreateHrisTaxwithholdingMappedArrayOfHrisTaxwithholding5([]shared.HrisTaxwithholding5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisTaxwithholdingMapped.Type {
	case shared.HrisTaxwithholdingMappedTypeMapOfAny:
		// hrisTaxwithholdingMapped.MapOfAny is populated
	case shared.HrisTaxwithholdingMappedTypeStr:
		// hrisTaxwithholdingMapped.Str is populated
	case shared.HrisTaxwithholdingMappedTypeNumber:
		// hrisTaxwithholdingMapped.Number is populated
	case shared.HrisTaxwithholdingMappedTypeBoolean:
		// hrisTaxwithholdingMapped.Boolean is populated
	case shared.HrisTaxwithholdingMappedTypeArrayOfHrisTaxwithholding5:
		// hrisTaxwithholdingMapped.ArrayOfHrisTaxwithholding5 is populated
}
```
