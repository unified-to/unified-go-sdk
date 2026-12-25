# AtsActivity5


## Supported Types

### AtsActivity1

```go
atsActivity5 := shared.CreateAtsActivity5AtsActivity1(shared.AtsActivity1{/* values here */})
```

### 

```go
atsActivity5 := shared.CreateAtsActivity5Str(string{/* values here */})
```

### 

```go
atsActivity5 := shared.CreateAtsActivity5Number(float64{/* values here */})
```

### 

```go
atsActivity5 := shared.CreateAtsActivity5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch atsActivity5.Type {
	case shared.AtsActivity5TypeAtsActivity1:
		// atsActivity5.AtsActivity1 is populated
	case shared.AtsActivity5TypeStr:
		// atsActivity5.Str is populated
	case shared.AtsActivity5TypeNumber:
		// atsActivity5.Number is populated
	case shared.AtsActivity5TypeBoolean:
		// atsActivity5.Boolean is populated
}
```
