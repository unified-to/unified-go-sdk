# PropertyResident5


## Supported Types

### PropertyResident1

```go
propertyResident5 := shared.CreatePropertyResident5PropertyResident1(shared.PropertyResident1{/* values here */})
```

### 

```go
propertyResident5 := shared.CreatePropertyResident5Str(string{/* values here */})
```

### 

```go
propertyResident5 := shared.CreatePropertyResident5Number(float64{/* values here */})
```

### 

```go
propertyResident5 := shared.CreatePropertyResident5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyResident5.Type {
	case shared.PropertyResident5TypePropertyResident1:
		// propertyResident5.PropertyResident1 is populated
	case shared.PropertyResident5TypeStr:
		// propertyResident5.Str is populated
	case shared.PropertyResident5TypeNumber:
		// propertyResident5.Number is populated
	case shared.PropertyResident5TypeBoolean:
		// propertyResident5.Boolean is populated
}
```
