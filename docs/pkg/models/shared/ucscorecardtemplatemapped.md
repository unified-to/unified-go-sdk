# UcScorecardtemplateMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
ucScorecardtemplateMapped := shared.CreateUcScorecardtemplateMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
ucScorecardtemplateMapped := shared.CreateUcScorecardtemplateMappedStr(string{/* values here */})
```

### 

```go
ucScorecardtemplateMapped := shared.CreateUcScorecardtemplateMappedNumber(float64{/* values here */})
```

### 

```go
ucScorecardtemplateMapped := shared.CreateUcScorecardtemplateMappedBoolean(bool{/* values here */})
```

### 

```go
ucScorecardtemplateMapped := shared.CreateUcScorecardtemplateMappedArrayOfUcScorecardtemplate5([]shared.UcScorecardtemplate5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch ucScorecardtemplateMapped.Type {
	case shared.UcScorecardtemplateMappedTypeMapOfAny:
		// ucScorecardtemplateMapped.MapOfAny is populated
	case shared.UcScorecardtemplateMappedTypeStr:
		// ucScorecardtemplateMapped.Str is populated
	case shared.UcScorecardtemplateMappedTypeNumber:
		// ucScorecardtemplateMapped.Number is populated
	case shared.UcScorecardtemplateMappedTypeBoolean:
		// ucScorecardtemplateMapped.Boolean is populated
	case shared.UcScorecardtemplateMappedTypeArrayOfUcScorecardtemplate5:
		// ucScorecardtemplateMapped.ArrayOfUcScorecardtemplate5 is populated
}
```
