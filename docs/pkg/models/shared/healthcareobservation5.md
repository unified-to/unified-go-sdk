# HealthcareObservation5


## Supported Types

### HealthcareObservation1

```go
healthcareObservation5 := shared.CreateHealthcareObservation5HealthcareObservation1(shared.HealthcareObservation1{/* values here */})
```

### 

```go
healthcareObservation5 := shared.CreateHealthcareObservation5Str(string{/* values here */})
```

### 

```go
healthcareObservation5 := shared.CreateHealthcareObservation5Number(float64{/* values here */})
```

### 

```go
healthcareObservation5 := shared.CreateHealthcareObservation5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareObservation5.Type {
	case shared.HealthcareObservation5TypeHealthcareObservation1:
		// healthcareObservation5.HealthcareObservation1 is populated
	case shared.HealthcareObservation5TypeStr:
		// healthcareObservation5.Str is populated
	case shared.HealthcareObservation5TypeNumber:
		// healthcareObservation5.Number is populated
	case shared.HealthcareObservation5TypeBoolean:
		// healthcareObservation5.Boolean is populated
}
```
