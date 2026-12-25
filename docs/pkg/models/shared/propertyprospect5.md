# PropertyProspect5


## Supported Types

### PropertyProspect1

```go
propertyProspect5 := shared.CreatePropertyProspect5PropertyProspect1(shared.PropertyProspect1{/* values here */})
```

### 

```go
propertyProspect5 := shared.CreatePropertyProspect5Str(string{/* values here */})
```

### 

```go
propertyProspect5 := shared.CreatePropertyProspect5Number(float64{/* values here */})
```

### 

```go
propertyProspect5 := shared.CreatePropertyProspect5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyProspect5.Type {
	case shared.PropertyProspect5TypePropertyProspect1:
		// propertyProspect5.PropertyProspect1 is populated
	case shared.PropertyProspect5TypeStr:
		// propertyProspect5.Str is populated
	case shared.PropertyProspect5TypeNumber:
		// propertyProspect5.Number is populated
	case shared.PropertyProspect5TypeBoolean:
		// propertyProspect5.Boolean is populated
}
```
