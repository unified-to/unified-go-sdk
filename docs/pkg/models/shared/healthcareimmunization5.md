# HealthcareImmunization5


## Supported Types

### HealthcareImmunization1

```go
healthcareImmunization5 := shared.CreateHealthcareImmunization5HealthcareImmunization1(shared.HealthcareImmunization1{/* values here */})
```

### 

```go
healthcareImmunization5 := shared.CreateHealthcareImmunization5Str(string{/* values here */})
```

### 

```go
healthcareImmunization5 := shared.CreateHealthcareImmunization5Number(float64{/* values here */})
```

### 

```go
healthcareImmunization5 := shared.CreateHealthcareImmunization5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareImmunization5.Type {
	case shared.HealthcareImmunization5TypeHealthcareImmunization1:
		// healthcareImmunization5.HealthcareImmunization1 is populated
	case shared.HealthcareImmunization5TypeStr:
		// healthcareImmunization5.Str is populated
	case shared.HealthcareImmunization5TypeNumber:
		// healthcareImmunization5.Number is populated
	case shared.HealthcareImmunization5TypeBoolean:
		// healthcareImmunization5.Boolean is populated
}
```
