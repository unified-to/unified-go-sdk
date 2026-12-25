# DmsPartMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
dmsPartMapped := shared.CreateDmsPartMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
dmsPartMapped := shared.CreateDmsPartMappedStr(string{/* values here */})
```

### 

```go
dmsPartMapped := shared.CreateDmsPartMappedNumber(float64{/* values here */})
```

### 

```go
dmsPartMapped := shared.CreateDmsPartMappedBoolean(bool{/* values here */})
```

### 

```go
dmsPartMapped := shared.CreateDmsPartMappedArrayOfDmsPart5([]shared.DmsPart5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch dmsPartMapped.Type {
	case shared.DmsPartMappedTypeMapOfAny:
		// dmsPartMapped.MapOfAny is populated
	case shared.DmsPartMappedTypeStr:
		// dmsPartMapped.Str is populated
	case shared.DmsPartMappedTypeNumber:
		// dmsPartMapped.Number is populated
	case shared.DmsPartMappedTypeBoolean:
		// dmsPartMapped.Boolean is populated
	case shared.DmsPartMappedTypeArrayOfDmsPart5:
		// dmsPartMapped.ArrayOfDmsPart5 is populated
}
```
