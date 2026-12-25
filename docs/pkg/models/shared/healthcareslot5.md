# HealthcareSlot5


## Supported Types

### HealthcareSlot1

```go
healthcareSlot5 := shared.CreateHealthcareSlot5HealthcareSlot1(shared.HealthcareSlot1{/* values here */})
```

### 

```go
healthcareSlot5 := shared.CreateHealthcareSlot5Str(string{/* values here */})
```

### 

```go
healthcareSlot5 := shared.CreateHealthcareSlot5Number(float64{/* values here */})
```

### 

```go
healthcareSlot5 := shared.CreateHealthcareSlot5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareSlot5.Type {
	case shared.HealthcareSlot5TypeHealthcareSlot1:
		// healthcareSlot5.HealthcareSlot1 is populated
	case shared.HealthcareSlot5TypeStr:
		// healthcareSlot5.Str is populated
	case shared.HealthcareSlot5TypeNumber:
		// healthcareSlot5.Number is populated
	case shared.HealthcareSlot5TypeBoolean:
		// healthcareSlot5.Boolean is populated
}
```
