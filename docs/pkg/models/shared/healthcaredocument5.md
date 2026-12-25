# HealthcareDocument5


## Supported Types

### HealthcareDocument1

```go
healthcareDocument5 := shared.CreateHealthcareDocument5HealthcareDocument1(shared.HealthcareDocument1{/* values here */})
```

### 

```go
healthcareDocument5 := shared.CreateHealthcareDocument5Str(string{/* values here */})
```

### 

```go
healthcareDocument5 := shared.CreateHealthcareDocument5Number(float64{/* values here */})
```

### 

```go
healthcareDocument5 := shared.CreateHealthcareDocument5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareDocument5.Type {
	case shared.HealthcareDocument5TypeHealthcareDocument1:
		// healthcareDocument5.HealthcareDocument1 is populated
	case shared.HealthcareDocument5TypeStr:
		// healthcareDocument5.Str is populated
	case shared.HealthcareDocument5TypeNumber:
		// healthcareDocument5.Number is populated
	case shared.HealthcareDocument5TypeBoolean:
		// healthcareDocument5.Boolean is populated
}
```
