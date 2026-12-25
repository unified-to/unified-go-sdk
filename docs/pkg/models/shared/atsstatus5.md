# AtsStatus5


## Supported Types

### AtsStatus1

```go
atsStatus5 := shared.CreateAtsStatus5AtsStatus1(shared.AtsStatus1{/* values here */})
```

### 

```go
atsStatus5 := shared.CreateAtsStatus5Str(string{/* values here */})
```

### 

```go
atsStatus5 := shared.CreateAtsStatus5Number(float64{/* values here */})
```

### 

```go
atsStatus5 := shared.CreateAtsStatus5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch atsStatus5.Type {
	case shared.AtsStatus5TypeAtsStatus1:
		// atsStatus5.AtsStatus1 is populated
	case shared.AtsStatus5TypeStr:
		// atsStatus5.Str is populated
	case shared.AtsStatus5TypeNumber:
		// atsStatus5.Number is populated
	case shared.AtsStatus5TypeBoolean:
		// atsStatus5.Boolean is populated
}
```
