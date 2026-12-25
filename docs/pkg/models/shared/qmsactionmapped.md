# QmsActionMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
qmsActionMapped := shared.CreateQmsActionMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
qmsActionMapped := shared.CreateQmsActionMappedStr(string{/* values here */})
```

### 

```go
qmsActionMapped := shared.CreateQmsActionMappedNumber(float64{/* values here */})
```

### 

```go
qmsActionMapped := shared.CreateQmsActionMappedBoolean(bool{/* values here */})
```

### 

```go
qmsActionMapped := shared.CreateQmsActionMappedArrayOfQmsAction5([]shared.QmsAction5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch qmsActionMapped.Type {
	case shared.QmsActionMappedTypeMapOfAny:
		// qmsActionMapped.MapOfAny is populated
	case shared.QmsActionMappedTypeStr:
		// qmsActionMapped.Str is populated
	case shared.QmsActionMappedTypeNumber:
		// qmsActionMapped.Number is populated
	case shared.QmsActionMappedTypeBoolean:
		// qmsActionMapped.Boolean is populated
	case shared.QmsActionMappedTypeArrayOfQmsAction5:
		// qmsActionMapped.ArrayOfQmsAction5 is populated
}
```
