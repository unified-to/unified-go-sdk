# HealthcareCondition5


## Supported Types

### HealthcareCondition1

```go
healthcareCondition5 := shared.CreateHealthcareCondition5HealthcareCondition1(shared.HealthcareCondition1{/* values here */})
```

### 

```go
healthcareCondition5 := shared.CreateHealthcareCondition5Str(string{/* values here */})
```

### 

```go
healthcareCondition5 := shared.CreateHealthcareCondition5Number(float64{/* values here */})
```

### 

```go
healthcareCondition5 := shared.CreateHealthcareCondition5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareCondition5.Type {
	case shared.HealthcareCondition5TypeHealthcareCondition1:
		// healthcareCondition5.HealthcareCondition1 is populated
	case shared.HealthcareCondition5TypeStr:
		// healthcareCondition5.Str is populated
	case shared.HealthcareCondition5TypeNumber:
		// healthcareCondition5.Number is populated
	case shared.HealthcareCondition5TypeBoolean:
		// healthcareCondition5.Boolean is populated
}
```
