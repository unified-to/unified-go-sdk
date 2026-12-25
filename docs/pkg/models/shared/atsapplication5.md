# AtsApplication5


## Supported Types

### AtsApplication1

```go
atsApplication5 := shared.CreateAtsApplication5AtsApplication1(shared.AtsApplication1{/* values here */})
```

### 

```go
atsApplication5 := shared.CreateAtsApplication5Str(string{/* values here */})
```

### 

```go
atsApplication5 := shared.CreateAtsApplication5Number(float64{/* values here */})
```

### 

```go
atsApplication5 := shared.CreateAtsApplication5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch atsApplication5.Type {
	case shared.AtsApplication5TypeAtsApplication1:
		// atsApplication5.AtsApplication1 is populated
	case shared.AtsApplication5TypeStr:
		// atsApplication5.Str is populated
	case shared.AtsApplication5TypeNumber:
		// atsApplication5.Number is populated
	case shared.AtsApplication5TypeBoolean:
		// atsApplication5.Boolean is populated
}
```
