# DmsPartsaleMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
dmsPartsaleMapped := shared.CreateDmsPartsaleMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
dmsPartsaleMapped := shared.CreateDmsPartsaleMappedStr(string{/* values here */})
```

### 

```go
dmsPartsaleMapped := shared.CreateDmsPartsaleMappedNumber(float64{/* values here */})
```

### 

```go
dmsPartsaleMapped := shared.CreateDmsPartsaleMappedBoolean(bool{/* values here */})
```

### 

```go
dmsPartsaleMapped := shared.CreateDmsPartsaleMappedArrayOfDmsPartsale5([]shared.DmsPartsale5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch dmsPartsaleMapped.Type {
	case shared.DmsPartsaleMappedTypeMapOfAny:
		// dmsPartsaleMapped.MapOfAny is populated
	case shared.DmsPartsaleMappedTypeStr:
		// dmsPartsaleMapped.Str is populated
	case shared.DmsPartsaleMappedTypeNumber:
		// dmsPartsaleMapped.Number is populated
	case shared.DmsPartsaleMappedTypeBoolean:
		// dmsPartsaleMapped.Boolean is populated
	case shared.DmsPartsaleMappedTypeArrayOfDmsPartsale5:
		// dmsPartsaleMapped.ArrayOfDmsPartsale5 is populated
}
```
