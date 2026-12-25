# DmsVehicleMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
dmsVehicleMapped := shared.CreateDmsVehicleMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
dmsVehicleMapped := shared.CreateDmsVehicleMappedStr(string{/* values here */})
```

### 

```go
dmsVehicleMapped := shared.CreateDmsVehicleMappedNumber(float64{/* values here */})
```

### 

```go
dmsVehicleMapped := shared.CreateDmsVehicleMappedBoolean(bool{/* values here */})
```

### 

```go
dmsVehicleMapped := shared.CreateDmsVehicleMappedArrayOfDmsVehicle5([]shared.DmsVehicle5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch dmsVehicleMapped.Type {
	case shared.DmsVehicleMappedTypeMapOfAny:
		// dmsVehicleMapped.MapOfAny is populated
	case shared.DmsVehicleMappedTypeStr:
		// dmsVehicleMapped.Str is populated
	case shared.DmsVehicleMappedTypeNumber:
		// dmsVehicleMapped.Number is populated
	case shared.DmsVehicleMappedTypeBoolean:
		// dmsVehicleMapped.Boolean is populated
	case shared.DmsVehicleMappedTypeArrayOfDmsVehicle5:
		// dmsVehicleMapped.ArrayOfDmsVehicle5 is populated
}
```
