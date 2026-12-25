# PropertyReservation5


## Supported Types

### PropertyReservation1

```go
propertyReservation5 := shared.CreatePropertyReservation5PropertyReservation1(shared.PropertyReservation1{/* values here */})
```

### 

```go
propertyReservation5 := shared.CreatePropertyReservation5Str(string{/* values here */})
```

### 

```go
propertyReservation5 := shared.CreatePropertyReservation5Number(float64{/* values here */})
```

### 

```go
propertyReservation5 := shared.CreatePropertyReservation5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyReservation5.Type {
	case shared.PropertyReservation5TypePropertyReservation1:
		// propertyReservation5.PropertyReservation1 is populated
	case shared.PropertyReservation5TypeStr:
		// propertyReservation5.Str is populated
	case shared.PropertyReservation5TypeNumber:
		// propertyReservation5.Number is populated
	case shared.PropertyReservation5TypeBoolean:
		// propertyReservation5.Boolean is populated
}
```
