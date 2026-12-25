# GenaiAgent5


## Supported Types

### GenaiAgent1

```go
genaiAgent5 := shared.CreateGenaiAgent5GenaiAgent1(shared.GenaiAgent1{/* values here */})
```

### 

```go
genaiAgent5 := shared.CreateGenaiAgent5Str(string{/* values here */})
```

### 

```go
genaiAgent5 := shared.CreateGenaiAgent5Number(float64{/* values here */})
```

### 

```go
genaiAgent5 := shared.CreateGenaiAgent5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch genaiAgent5.Type {
	case shared.GenaiAgent5TypeGenaiAgent1:
		// genaiAgent5.GenaiAgent1 is populated
	case shared.GenaiAgent5TypeStr:
		// genaiAgent5.Str is populated
	case shared.GenaiAgent5TypeNumber:
		// genaiAgent5.Number is populated
	case shared.GenaiAgent5TypeBoolean:
		// genaiAgent5.Boolean is populated
}
```
