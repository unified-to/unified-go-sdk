# AtsCompany5


## Supported Types

### AtsCompany1

```go
atsCompany5 := shared.CreateAtsCompany5AtsCompany1(shared.AtsCompany1{/* values here */})
```

### 

```go
atsCompany5 := shared.CreateAtsCompany5Str(string{/* values here */})
```

### 

```go
atsCompany5 := shared.CreateAtsCompany5Number(float64{/* values here */})
```

### 

```go
atsCompany5 := shared.CreateAtsCompany5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch atsCompany5.Type {
	case shared.AtsCompany5TypeAtsCompany1:
		// atsCompany5.AtsCompany1 is populated
	case shared.AtsCompany5TypeStr:
		// atsCompany5.Str is populated
	case shared.AtsCompany5TypeNumber:
		// atsCompany5.Number is populated
	case shared.AtsCompany5TypeBoolean:
		// atsCompany5.Boolean is populated
}
```
