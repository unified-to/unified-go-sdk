# AtsCandidate5


## Supported Types

### AtsCandidate1

```go
atsCandidate5 := shared.CreateAtsCandidate5AtsCandidate1(shared.AtsCandidate1{/* values here */})
```

### 

```go
atsCandidate5 := shared.CreateAtsCandidate5Str(string{/* values here */})
```

### 

```go
atsCandidate5 := shared.CreateAtsCandidate5Number(float64{/* values here */})
```

### 

```go
atsCandidate5 := shared.CreateAtsCandidate5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch atsCandidate5.Type {
	case shared.AtsCandidate5TypeAtsCandidate1:
		// atsCandidate5.AtsCandidate1 is populated
	case shared.AtsCandidate5TypeStr:
		// atsCandidate5.Str is populated
	case shared.AtsCandidate5TypeNumber:
		// atsCandidate5.Number is populated
	case shared.AtsCandidate5TypeBoolean:
		// atsCandidate5.Boolean is populated
}
```
