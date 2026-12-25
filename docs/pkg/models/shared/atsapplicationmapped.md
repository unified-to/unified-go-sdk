# AtsApplicationMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
atsApplicationMapped := shared.CreateAtsApplicationMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
atsApplicationMapped := shared.CreateAtsApplicationMappedStr(string{/* values here */})
```

### 

```go
atsApplicationMapped := shared.CreateAtsApplicationMappedNumber(float64{/* values here */})
```

### 

```go
atsApplicationMapped := shared.CreateAtsApplicationMappedBoolean(bool{/* values here */})
```

### 

```go
atsApplicationMapped := shared.CreateAtsApplicationMappedArrayOfAtsApplication5([]shared.AtsApplication5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch atsApplicationMapped.Type {
	case shared.AtsApplicationMappedTypeMapOfAny:
		// atsApplicationMapped.MapOfAny is populated
	case shared.AtsApplicationMappedTypeStr:
		// atsApplicationMapped.Str is populated
	case shared.AtsApplicationMappedTypeNumber:
		// atsApplicationMapped.Number is populated
	case shared.AtsApplicationMappedTypeBoolean:
		// atsApplicationMapped.Boolean is populated
	case shared.AtsApplicationMappedTypeArrayOfAtsApplication5:
		// atsApplicationMapped.ArrayOfAtsApplication5 is populated
}
```
