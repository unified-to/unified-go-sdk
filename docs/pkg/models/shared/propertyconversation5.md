# PropertyConversation5


## Supported Types

### PropertyConversation1

```go
propertyConversation5 := shared.CreatePropertyConversation5PropertyConversation1(shared.PropertyConversation1{/* values here */})
```

### 

```go
propertyConversation5 := shared.CreatePropertyConversation5Str(string{/* values here */})
```

### 

```go
propertyConversation5 := shared.CreatePropertyConversation5Number(float64{/* values here */})
```

### 

```go
propertyConversation5 := shared.CreatePropertyConversation5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyConversation5.Type {
	case shared.PropertyConversation5TypePropertyConversation1:
		// propertyConversation5.PropertyConversation1 is populated
	case shared.PropertyConversation5TypeStr:
		// propertyConversation5.Str is populated
	case shared.PropertyConversation5TypeNumber:
		// propertyConversation5.Number is populated
	case shared.PropertyConversation5TypeBoolean:
		// propertyConversation5.Boolean is populated
}
```
