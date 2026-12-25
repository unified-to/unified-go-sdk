# AtsScorecardMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
atsScorecardMapped := shared.CreateAtsScorecardMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
atsScorecardMapped := shared.CreateAtsScorecardMappedStr(string{/* values here */})
```

### 

```go
atsScorecardMapped := shared.CreateAtsScorecardMappedNumber(float64{/* values here */})
```

### 

```go
atsScorecardMapped := shared.CreateAtsScorecardMappedBoolean(bool{/* values here */})
```

### 

```go
atsScorecardMapped := shared.CreateAtsScorecardMappedArrayOfAtsScorecard5([]shared.AtsScorecard5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch atsScorecardMapped.Type {
	case shared.AtsScorecardMappedTypeMapOfAny:
		// atsScorecardMapped.MapOfAny is populated
	case shared.AtsScorecardMappedTypeStr:
		// atsScorecardMapped.Str is populated
	case shared.AtsScorecardMappedTypeNumber:
		// atsScorecardMapped.Number is populated
	case shared.AtsScorecardMappedTypeBoolean:
		// atsScorecardMapped.Boolean is populated
	case shared.AtsScorecardMappedTypeArrayOfAtsScorecard5:
		// atsScorecardMapped.ArrayOfAtsScorecard5 is populated
}
```
