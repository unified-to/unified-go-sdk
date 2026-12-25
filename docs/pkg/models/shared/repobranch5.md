# RepoBranch5


## Supported Types

### RepoBranch1

```go
repoBranch5 := shared.CreateRepoBranch5RepoBranch1(shared.RepoBranch1{/* values here */})
```

### 

```go
repoBranch5 := shared.CreateRepoBranch5Str(string{/* values here */})
```

### 

```go
repoBranch5 := shared.CreateRepoBranch5Number(float64{/* values here */})
```

### 

```go
repoBranch5 := shared.CreateRepoBranch5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch repoBranch5.Type {
	case shared.RepoBranch5TypeRepoBranch1:
		// repoBranch5.RepoBranch1 is populated
	case shared.RepoBranch5TypeStr:
		// repoBranch5.Str is populated
	case shared.RepoBranch5TypeNumber:
		// repoBranch5.Number is populated
	case shared.RepoBranch5TypeBoolean:
		// repoBranch5.Boolean is populated
}
```
