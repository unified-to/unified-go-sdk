# GenaiConversation5


## Supported Types

### GenaiConversation1

```go
genaiConversation5 := shared.CreateGenaiConversation5GenaiConversation1(shared.GenaiConversation1{/* values here */})
```

### 

```go
genaiConversation5 := shared.CreateGenaiConversation5Str(string{/* values here */})
```

### 

```go
genaiConversation5 := shared.CreateGenaiConversation5Number(float64{/* values here */})
```

### 

```go
genaiConversation5 := shared.CreateGenaiConversation5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch genaiConversation5.Type {
	case shared.GenaiConversation5TypeGenaiConversation1:
		// genaiConversation5.GenaiConversation1 is populated
	case shared.GenaiConversation5TypeStr:
		// genaiConversation5.Str is populated
	case shared.GenaiConversation5TypeNumber:
		// genaiConversation5.Number is populated
	case shared.GenaiConversation5TypeBoolean:
		// genaiConversation5.Boolean is populated
}
```
