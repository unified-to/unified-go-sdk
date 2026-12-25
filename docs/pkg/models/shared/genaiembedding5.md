# GenaiEmbedding5


## Supported Types

### GenaiEmbedding1

```go
genaiEmbedding5 := shared.CreateGenaiEmbedding5GenaiEmbedding1(shared.GenaiEmbedding1{/* values here */})
```

### 

```go
genaiEmbedding5 := shared.CreateGenaiEmbedding5Str(string{/* values here */})
```

### 

```go
genaiEmbedding5 := shared.CreateGenaiEmbedding5Number(float64{/* values here */})
```

### 

```go
genaiEmbedding5 := shared.CreateGenaiEmbedding5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch genaiEmbedding5.Type {
	case shared.GenaiEmbedding5TypeGenaiEmbedding1:
		// genaiEmbedding5.GenaiEmbedding1 is populated
	case shared.GenaiEmbedding5TypeStr:
		// genaiEmbedding5.Str is populated
	case shared.GenaiEmbedding5TypeNumber:
		// genaiEmbedding5.Number is populated
	case shared.GenaiEmbedding5TypeBoolean:
		// genaiEmbedding5.Boolean is populated
}
```
