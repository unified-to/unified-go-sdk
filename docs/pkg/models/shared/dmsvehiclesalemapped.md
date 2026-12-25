# DmsVehiclesaleMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
dmsVehiclesaleMapped := shared.CreateDmsVehiclesaleMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
dmsVehiclesaleMapped := shared.CreateDmsVehiclesaleMappedStr(string{/* values here */})
```

### 

```go
dmsVehiclesaleMapped := shared.CreateDmsVehiclesaleMappedNumber(float64{/* values here */})
```

### 

```go
dmsVehiclesaleMapped := shared.CreateDmsVehiclesaleMappedBoolean(bool{/* values here */})
```

### 

```go
dmsVehiclesaleMapped := shared.CreateDmsVehiclesaleMappedArrayOfDmsVehiclesale5([]shared.DmsVehiclesale5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch dmsVehiclesaleMapped.Type {
	case shared.DmsVehiclesaleMappedTypeMapOfAny:
		// dmsVehiclesaleMapped.MapOfAny is populated
	case shared.DmsVehiclesaleMappedTypeStr:
		// dmsVehiclesaleMapped.Str is populated
	case shared.DmsVehiclesaleMappedTypeNumber:
		// dmsVehiclesaleMapped.Number is populated
	case shared.DmsVehiclesaleMappedTypeBoolean:
		// dmsVehiclesaleMapped.Boolean is populated
	case shared.DmsVehiclesaleMappedTypeArrayOfDmsVehiclesale5:
		// dmsVehiclesaleMapped.ArrayOfDmsVehiclesale5 is populated
}
```
