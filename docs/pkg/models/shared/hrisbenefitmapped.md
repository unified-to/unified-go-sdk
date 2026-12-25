# HrisBenefitMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
hrisBenefitMapped := shared.CreateHrisBenefitMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
hrisBenefitMapped := shared.CreateHrisBenefitMappedStr(string{/* values here */})
```

### 

```go
hrisBenefitMapped := shared.CreateHrisBenefitMappedNumber(float64{/* values here */})
```

### 

```go
hrisBenefitMapped := shared.CreateHrisBenefitMappedBoolean(bool{/* values here */})
```

### 

```go
hrisBenefitMapped := shared.CreateHrisBenefitMappedArrayOfHrisBenefit5([]shared.HrisBenefit5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisBenefitMapped.Type {
	case shared.HrisBenefitMappedTypeMapOfAny:
		// hrisBenefitMapped.MapOfAny is populated
	case shared.HrisBenefitMappedTypeStr:
		// hrisBenefitMapped.Str is populated
	case shared.HrisBenefitMappedTypeNumber:
		// hrisBenefitMapped.Number is populated
	case shared.HrisBenefitMappedTypeBoolean:
		// hrisBenefitMapped.Boolean is populated
	case shared.HrisBenefitMappedTypeArrayOfHrisBenefit5:
		// hrisBenefitMapped.ArrayOfHrisBenefit5 is populated
}
```
