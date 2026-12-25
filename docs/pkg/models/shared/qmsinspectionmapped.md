# QmsInspectionMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
qmsInspectionMapped := shared.CreateQmsInspectionMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
qmsInspectionMapped := shared.CreateQmsInspectionMappedStr(string{/* values here */})
```

### 

```go
qmsInspectionMapped := shared.CreateQmsInspectionMappedNumber(float64{/* values here */})
```

### 

```go
qmsInspectionMapped := shared.CreateQmsInspectionMappedBoolean(bool{/* values here */})
```

### 

```go
qmsInspectionMapped := shared.CreateQmsInspectionMappedArrayOfQmsInspection5([]shared.QmsInspection5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch qmsInspectionMapped.Type {
	case shared.QmsInspectionMappedTypeMapOfAny:
		// qmsInspectionMapped.MapOfAny is populated
	case shared.QmsInspectionMappedTypeStr:
		// qmsInspectionMapped.Str is populated
	case shared.QmsInspectionMappedTypeNumber:
		// qmsInspectionMapped.Number is populated
	case shared.QmsInspectionMappedTypeBoolean:
		// qmsInspectionMapped.Boolean is populated
	case shared.QmsInspectionMappedTypeArrayOfQmsInspection5:
		// qmsInspectionMapped.ArrayOfQmsInspection5 is populated
}
```
