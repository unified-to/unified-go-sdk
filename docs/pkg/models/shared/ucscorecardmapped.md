# UcScorecardMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
ucScorecardMapped := shared.CreateUcScorecardMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
ucScorecardMapped := shared.CreateUcScorecardMappedStr(string{/* values here */})
```

### 

```go
ucScorecardMapped := shared.CreateUcScorecardMappedNumber(float64{/* values here */})
```

### 

```go
ucScorecardMapped := shared.CreateUcScorecardMappedBoolean(bool{/* values here */})
```

### 

```go
ucScorecardMapped := shared.CreateUcScorecardMappedArrayOfUcScorecard5([]shared.UcScorecard5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch ucScorecardMapped.Type {
	case shared.UcScorecardMappedTypeMapOfAny:
		// ucScorecardMapped.MapOfAny is populated
	case shared.UcScorecardMappedTypeStr:
		// ucScorecardMapped.Str is populated
	case shared.UcScorecardMappedTypeNumber:
		// ucScorecardMapped.Number is populated
	case shared.UcScorecardMappedTypeBoolean:
		// ucScorecardMapped.Boolean is populated
	case shared.UcScorecardMappedTypeArrayOfUcScorecard5:
		// ucScorecardMapped.ArrayOfUcScorecard5 is populated
}
```
