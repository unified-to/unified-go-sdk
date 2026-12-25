# GenaiDecision5


## Supported Types

### GenaiDecision1

```go
genaiDecision5 := shared.CreateGenaiDecision5GenaiDecision1(shared.GenaiDecision1{/* values here */})
```

### 

```go
genaiDecision5 := shared.CreateGenaiDecision5Str(string{/* values here */})
```

### 

```go
genaiDecision5 := shared.CreateGenaiDecision5Number(float64{/* values here */})
```

### 

```go
genaiDecision5 := shared.CreateGenaiDecision5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch genaiDecision5.Type {
	case shared.GenaiDecision5TypeGenaiDecision1:
		// genaiDecision5.GenaiDecision1 is populated
	case shared.GenaiDecision5TypeStr:
		// genaiDecision5.Str is populated
	case shared.GenaiDecision5TypeNumber:
		// genaiDecision5.Number is populated
	case shared.GenaiDecision5TypeBoolean:
		// genaiDecision5.Boolean is populated
}
```
