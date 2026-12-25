# UcScorecardtemplate5


## Supported Types

### UcScorecardtemplate1

```go
ucScorecardtemplate5 := shared.CreateUcScorecardtemplate5UcScorecardtemplate1(shared.UcScorecardtemplate1{/* values here */})
```

### 

```go
ucScorecardtemplate5 := shared.CreateUcScorecardtemplate5Str(string{/* values here */})
```

### 

```go
ucScorecardtemplate5 := shared.CreateUcScorecardtemplate5Number(float64{/* values here */})
```

### 

```go
ucScorecardtemplate5 := shared.CreateUcScorecardtemplate5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch ucScorecardtemplate5.Type {
	case shared.UcScorecardtemplate5TypeUcScorecardtemplate1:
		// ucScorecardtemplate5.UcScorecardtemplate1 is populated
	case shared.UcScorecardtemplate5TypeStr:
		// ucScorecardtemplate5.Str is populated
	case shared.UcScorecardtemplate5TypeNumber:
		// ucScorecardtemplate5.Number is populated
	case shared.UcScorecardtemplate5TypeBoolean:
		// ucScorecardtemplate5.Boolean is populated
}
```
