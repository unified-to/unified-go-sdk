# AtsJob5


## Supported Types

### AtsJob1

```go
atsJob5 := shared.CreateAtsJob5AtsJob1(shared.AtsJob1{/* values here */})
```

### 

```go
atsJob5 := shared.CreateAtsJob5Str(string{/* values here */})
```

### 

```go
atsJob5 := shared.CreateAtsJob5Number(float64{/* values here */})
```

### 

```go
atsJob5 := shared.CreateAtsJob5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch atsJob5.Type {
	case shared.AtsJob5TypeAtsJob1:
		// atsJob5.AtsJob1 is populated
	case shared.AtsJob5TypeStr:
		// atsJob5.Str is populated
	case shared.AtsJob5TypeNumber:
		// atsJob5.Number is populated
	case shared.AtsJob5TypeBoolean:
		// atsJob5.Boolean is populated
}
```
