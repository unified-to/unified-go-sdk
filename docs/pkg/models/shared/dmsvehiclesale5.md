# DmsVehiclesale5


## Supported Types

### DmsVehiclesale1

```go
dmsVehiclesale5 := shared.CreateDmsVehiclesale5DmsVehiclesale1(shared.DmsVehiclesale1{/* values here */})
```

### 

```go
dmsVehiclesale5 := shared.CreateDmsVehiclesale5Str(string{/* values here */})
```

### 

```go
dmsVehiclesale5 := shared.CreateDmsVehiclesale5Number(float64{/* values here */})
```

### 

```go
dmsVehiclesale5 := shared.CreateDmsVehiclesale5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch dmsVehiclesale5.Type {
	case shared.DmsVehiclesale5TypeDmsVehiclesale1:
		// dmsVehiclesale5.DmsVehiclesale1 is populated
	case shared.DmsVehiclesale5TypeStr:
		// dmsVehiclesale5.Str is populated
	case shared.DmsVehiclesale5TypeNumber:
		// dmsVehiclesale5.Number is populated
	case shared.DmsVehiclesale5TypeBoolean:
		// dmsVehiclesale5.Boolean is populated
}
```
