# AffiliateProgramMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
affiliateProgramMapped := shared.CreateAffiliateProgramMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
affiliateProgramMapped := shared.CreateAffiliateProgramMappedStr(string{/* values here */})
```

### 

```go
affiliateProgramMapped := shared.CreateAffiliateProgramMappedNumber(float64{/* values here */})
```

### 

```go
affiliateProgramMapped := shared.CreateAffiliateProgramMappedBoolean(bool{/* values here */})
```

### 

```go
affiliateProgramMapped := shared.CreateAffiliateProgramMappedArrayOfAffiliateProgram5([]shared.AffiliateProgram5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch affiliateProgramMapped.Type {
	case shared.AffiliateProgramMappedTypeMapOfAny:
		// affiliateProgramMapped.MapOfAny is populated
	case shared.AffiliateProgramMappedTypeStr:
		// affiliateProgramMapped.Str is populated
	case shared.AffiliateProgramMappedTypeNumber:
		// affiliateProgramMapped.Number is populated
	case shared.AffiliateProgramMappedTypeBoolean:
		// affiliateProgramMapped.Boolean is populated
	case shared.AffiliateProgramMappedTypeArrayOfAffiliateProgram5:
		// affiliateProgramMapped.ArrayOfAffiliateProgram5 is populated
}
```
