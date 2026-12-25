# HealthcareGoal5


## Supported Types

### HealthcareGoal1

```go
healthcareGoal5 := shared.CreateHealthcareGoal5HealthcareGoal1(shared.HealthcareGoal1{/* values here */})
```

### 

```go
healthcareGoal5 := shared.CreateHealthcareGoal5Str(string{/* values here */})
```

### 

```go
healthcareGoal5 := shared.CreateHealthcareGoal5Number(float64{/* values here */})
```

### 

```go
healthcareGoal5 := shared.CreateHealthcareGoal5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareGoal5.Type {
	case shared.HealthcareGoal5TypeHealthcareGoal1:
		// healthcareGoal5.HealthcareGoal1 is populated
	case shared.HealthcareGoal5TypeStr:
		// healthcareGoal5.Str is populated
	case shared.HealthcareGoal5TypeNumber:
		// healthcareGoal5.Number is populated
	case shared.HealthcareGoal5TypeBoolean:
		// healthcareGoal5.Boolean is populated
}
```
