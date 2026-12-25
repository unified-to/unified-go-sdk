# AtsDocument5


## Supported Types

### AtsDocument1

```go
atsDocument5 := shared.CreateAtsDocument5AtsDocument1(shared.AtsDocument1{/* values here */})
```

### 

```go
atsDocument5 := shared.CreateAtsDocument5Str(string{/* values here */})
```

### 

```go
atsDocument5 := shared.CreateAtsDocument5Number(float64{/* values here */})
```

### 

```go
atsDocument5 := shared.CreateAtsDocument5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch atsDocument5.Type {
	case shared.AtsDocument5TypeAtsDocument1:
		// atsDocument5.AtsDocument1 is populated
	case shared.AtsDocument5TypeStr:
		// atsDocument5.Str is populated
	case shared.AtsDocument5TypeNumber:
		// atsDocument5.Number is populated
	case shared.AtsDocument5TypeBoolean:
		// atsDocument5.Boolean is populated
}
```
