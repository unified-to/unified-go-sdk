# GenaiOrganization5


## Supported Types

### GenaiOrganization1

```go
genaiOrganization5 := shared.CreateGenaiOrganization5GenaiOrganization1(shared.GenaiOrganization1{/* values here */})
```

### 

```go
genaiOrganization5 := shared.CreateGenaiOrganization5Str(string{/* values here */})
```

### 

```go
genaiOrganization5 := shared.CreateGenaiOrganization5Number(float64{/* values here */})
```

### 

```go
genaiOrganization5 := shared.CreateGenaiOrganization5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch genaiOrganization5.Type {
	case shared.GenaiOrganization5TypeGenaiOrganization1:
		// genaiOrganization5.GenaiOrganization1 is populated
	case shared.GenaiOrganization5TypeStr:
		// genaiOrganization5.Str is populated
	case shared.GenaiOrganization5TypeNumber:
		// genaiOrganization5.Number is populated
	case shared.GenaiOrganization5TypeBoolean:
		// genaiOrganization5.Boolean is populated
}
```
