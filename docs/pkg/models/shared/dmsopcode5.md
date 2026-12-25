# DmsOpcode5


## Supported Types

### DmsOpcode1

```go
dmsOpcode5 := shared.CreateDmsOpcode5DmsOpcode1(shared.DmsOpcode1{/* values here */})
```

### 

```go
dmsOpcode5 := shared.CreateDmsOpcode5Str(string{/* values here */})
```

### 

```go
dmsOpcode5 := shared.CreateDmsOpcode5Number(float64{/* values here */})
```

### 

```go
dmsOpcode5 := shared.CreateDmsOpcode5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch dmsOpcode5.Type {
	case shared.DmsOpcode5TypeDmsOpcode1:
		// dmsOpcode5.DmsOpcode1 is populated
	case shared.DmsOpcode5TypeStr:
		// dmsOpcode5.Str is populated
	case shared.DmsOpcode5TypeNumber:
		// dmsOpcode5.Number is populated
	case shared.DmsOpcode5TypeBoolean:
		// dmsOpcode5.Boolean is populated
}
```
