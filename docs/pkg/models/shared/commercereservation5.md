# CommerceReservation5


## Supported Types

### CommerceReservation1

```go
commerceReservation5 := shared.CreateCommerceReservation5CommerceReservation1(shared.CommerceReservation1{/* values here */})
```

### 

```go
commerceReservation5 := shared.CreateCommerceReservation5Str(string{/* values here */})
```

### 

```go
commerceReservation5 := shared.CreateCommerceReservation5Number(float64{/* values here */})
```

### 

```go
commerceReservation5 := shared.CreateCommerceReservation5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch commerceReservation5.Type {
	case shared.CommerceReservation5TypeCommerceReservation1:
		// commerceReservation5.CommerceReservation1 is populated
	case shared.CommerceReservation5TypeStr:
		// commerceReservation5.Str is populated
	case shared.CommerceReservation5TypeNumber:
		// commerceReservation5.Number is populated
	case shared.CommerceReservation5TypeBoolean:
		// commerceReservation5.Boolean is populated
}
```
