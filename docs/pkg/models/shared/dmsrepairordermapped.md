# DmsRepairorderMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
dmsRepairorderMapped := shared.CreateDmsRepairorderMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
dmsRepairorderMapped := shared.CreateDmsRepairorderMappedStr(string{/* values here */})
```

### 

```go
dmsRepairorderMapped := shared.CreateDmsRepairorderMappedNumber(float64{/* values here */})
```

### 

```go
dmsRepairorderMapped := shared.CreateDmsRepairorderMappedBoolean(bool{/* values here */})
```

### 

```go
dmsRepairorderMapped := shared.CreateDmsRepairorderMappedArrayOfDmsRepairorder5([]shared.DmsRepairorder5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch dmsRepairorderMapped.Type {
	case shared.DmsRepairorderMappedTypeMapOfAny:
		// dmsRepairorderMapped.MapOfAny is populated
	case shared.DmsRepairorderMappedTypeStr:
		// dmsRepairorderMapped.Str is populated
	case shared.DmsRepairorderMappedTypeNumber:
		// dmsRepairorderMapped.Number is populated
	case shared.DmsRepairorderMappedTypeBoolean:
		// dmsRepairorderMapped.Boolean is populated
	case shared.DmsRepairorderMappedTypeArrayOfDmsRepairorder5:
		// dmsRepairorderMapped.ArrayOfDmsRepairorder5 is populated
}
```
