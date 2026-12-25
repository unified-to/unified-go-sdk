# HealthcareCoverage5


## Supported Types

### HealthcareCoverage1

```go
healthcareCoverage5 := shared.CreateHealthcareCoverage5HealthcareCoverage1(shared.HealthcareCoverage1{/* values here */})
```

### 

```go
healthcareCoverage5 := shared.CreateHealthcareCoverage5Str(string{/* values here */})
```

### 

```go
healthcareCoverage5 := shared.CreateHealthcareCoverage5Number(float64{/* values here */})
```

### 

```go
healthcareCoverage5 := shared.CreateHealthcareCoverage5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareCoverage5.Type {
	case shared.HealthcareCoverage5TypeHealthcareCoverage1:
		// healthcareCoverage5.HealthcareCoverage1 is populated
	case shared.HealthcareCoverage5TypeStr:
		// healthcareCoverage5.Str is populated
	case shared.HealthcareCoverage5TypeNumber:
		// healthcareCoverage5.Number is populated
	case shared.HealthcareCoverage5TypeBoolean:
		// healthcareCoverage5.Boolean is populated
}
```
