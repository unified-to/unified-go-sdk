# PropertyLease5


## Supported Types

### PropertyLease1

```go
propertyLease5 := shared.CreatePropertyLease5PropertyLease1(shared.PropertyLease1{/* values here */})
```

### 

```go
propertyLease5 := shared.CreatePropertyLease5Str(string{/* values here */})
```

### 

```go
propertyLease5 := shared.CreatePropertyLease5Number(float64{/* values here */})
```

### 

```go
propertyLease5 := shared.CreatePropertyLease5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyLease5.Type {
	case shared.PropertyLease5TypePropertyLease1:
		// propertyLease5.PropertyLease1 is populated
	case shared.PropertyLease5TypeStr:
		// propertyLease5.Str is populated
	case shared.PropertyLease5TypeNumber:
		// propertyLease5.Number is populated
	case shared.PropertyLease5TypeBoolean:
		// propertyLease5.Boolean is populated
}
```
