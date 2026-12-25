# HrisGroupMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
hrisGroupMapped := shared.CreateHrisGroupMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
hrisGroupMapped := shared.CreateHrisGroupMappedStr(string{/* values here */})
```

### 

```go
hrisGroupMapped := shared.CreateHrisGroupMappedNumber(float64{/* values here */})
```

### 

```go
hrisGroupMapped := shared.CreateHrisGroupMappedBoolean(bool{/* values here */})
```

### 

```go
hrisGroupMapped := shared.CreateHrisGroupMappedArrayOfHrisGroup5([]shared.HrisGroup5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisGroupMapped.Type {
	case shared.HrisGroupMappedTypeMapOfAny:
		// hrisGroupMapped.MapOfAny is populated
	case shared.HrisGroupMappedTypeStr:
		// hrisGroupMapped.Str is populated
	case shared.HrisGroupMappedTypeNumber:
		// hrisGroupMapped.Number is populated
	case shared.HrisGroupMappedTypeBoolean:
		// hrisGroupMapped.Boolean is populated
	case shared.HrisGroupMappedTypeArrayOfHrisGroup5:
		// hrisGroupMapped.ArrayOfHrisGroup5 is populated
}
```
