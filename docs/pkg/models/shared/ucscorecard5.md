# UcScorecard5


## Supported Types

### UcScorecard1

```go
ucScorecard5 := shared.CreateUcScorecard5UcScorecard1(shared.UcScorecard1{/* values here */})
```

### 

```go
ucScorecard5 := shared.CreateUcScorecard5Str(string{/* values here */})
```

### 

```go
ucScorecard5 := shared.CreateUcScorecard5Number(float64{/* values here */})
```

### 

```go
ucScorecard5 := shared.CreateUcScorecard5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch ucScorecard5.Type {
	case shared.UcScorecard5TypeUcScorecard1:
		// ucScorecard5.UcScorecard1 is populated
	case shared.UcScorecard5TypeStr:
		// ucScorecard5.Str is populated
	case shared.UcScorecard5TypeNumber:
		// ucScorecard5.Number is populated
	case shared.UcScorecard5TypeBoolean:
		// ucScorecard5.Boolean is populated
}
```
