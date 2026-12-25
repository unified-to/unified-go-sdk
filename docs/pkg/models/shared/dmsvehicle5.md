# DmsVehicle5


## Supported Types

### DmsVehicle1

```go
dmsVehicle5 := shared.CreateDmsVehicle5DmsVehicle1(shared.DmsVehicle1{/* values here */})
```

### 

```go
dmsVehicle5 := shared.CreateDmsVehicle5Str(string{/* values here */})
```

### 

```go
dmsVehicle5 := shared.CreateDmsVehicle5Number(float64{/* values here */})
```

### 

```go
dmsVehicle5 := shared.CreateDmsVehicle5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch dmsVehicle5.Type {
	case shared.DmsVehicle5TypeDmsVehicle1:
		// dmsVehicle5.DmsVehicle1 is populated
	case shared.DmsVehicle5TypeStr:
		// dmsVehicle5.Str is populated
	case shared.DmsVehicle5TypeNumber:
		// dmsVehicle5.Number is populated
	case shared.DmsVehicle5TypeBoolean:
		// dmsVehicle5.Boolean is populated
}
```
