# PropertyChargeMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyChargeMapped := shared.CreatePropertyChargeMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyChargeMapped := shared.CreatePropertyChargeMappedStr(string{/* values here */})
```

### 

```go
propertyChargeMapped := shared.CreatePropertyChargeMappedNumber(float64{/* values here */})
```

### 

```go
propertyChargeMapped := shared.CreatePropertyChargeMappedBoolean(bool{/* values here */})
```

### 

```go
propertyChargeMapped := shared.CreatePropertyChargeMappedArrayOfPropertyCharge5([]shared.PropertyCharge5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyChargeMapped.Type {
	case shared.PropertyChargeMappedTypeMapOfAny:
		// propertyChargeMapped.MapOfAny is populated
	case shared.PropertyChargeMappedTypeStr:
		// propertyChargeMapped.Str is populated
	case shared.PropertyChargeMappedTypeNumber:
		// propertyChargeMapped.Number is populated
	case shared.PropertyChargeMappedTypeBoolean:
		// propertyChargeMapped.Boolean is populated
	case shared.PropertyChargeMappedTypeArrayOfPropertyCharge5:
		// propertyChargeMapped.ArrayOfPropertyCharge5 is populated
}
```
