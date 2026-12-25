# HealthcareEncounter5


## Supported Types

### HealthcareEncounter1

```go
healthcareEncounter5 := shared.CreateHealthcareEncounter5HealthcareEncounter1(shared.HealthcareEncounter1{/* values here */})
```

### 

```go
healthcareEncounter5 := shared.CreateHealthcareEncounter5Str(string{/* values here */})
```

### 

```go
healthcareEncounter5 := shared.CreateHealthcareEncounter5Number(float64{/* values here */})
```

### 

```go
healthcareEncounter5 := shared.CreateHealthcareEncounter5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareEncounter5.Type {
	case shared.HealthcareEncounter5TypeHealthcareEncounter1:
		// healthcareEncounter5.HealthcareEncounter1 is populated
	case shared.HealthcareEncounter5TypeStr:
		// healthcareEncounter5.Str is populated
	case shared.HealthcareEncounter5TypeNumber:
		// healthcareEncounter5.Number is populated
	case shared.HealthcareEncounter5TypeBoolean:
		// healthcareEncounter5.Boolean is populated
}
```
