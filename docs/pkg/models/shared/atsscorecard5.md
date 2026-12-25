# AtsScorecard5


## Supported Types

### AtsScorecard1

```go
atsScorecard5 := shared.CreateAtsScorecard5AtsScorecard1(shared.AtsScorecard1{/* values here */})
```

### 

```go
atsScorecard5 := shared.CreateAtsScorecard5Str(string{/* values here */})
```

### 

```go
atsScorecard5 := shared.CreateAtsScorecard5Number(float64{/* values here */})
```

### 

```go
atsScorecard5 := shared.CreateAtsScorecard5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch atsScorecard5.Type {
	case shared.AtsScorecard5TypeAtsScorecard1:
		// atsScorecard5.AtsScorecard1 is populated
	case shared.AtsScorecard5TypeStr:
		// atsScorecard5.Str is populated
	case shared.AtsScorecard5TypeNumber:
		// atsScorecard5.Number is populated
	case shared.AtsScorecard5TypeBoolean:
		// atsScorecard5.Boolean is populated
}
```
