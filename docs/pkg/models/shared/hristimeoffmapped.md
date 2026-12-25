# HrisTimeoffMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
hrisTimeoffMapped := shared.CreateHrisTimeoffMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
hrisTimeoffMapped := shared.CreateHrisTimeoffMappedStr(string{/* values here */})
```

### 

```go
hrisTimeoffMapped := shared.CreateHrisTimeoffMappedNumber(float64{/* values here */})
```

### 

```go
hrisTimeoffMapped := shared.CreateHrisTimeoffMappedBoolean(bool{/* values here */})
```

### 

```go
hrisTimeoffMapped := shared.CreateHrisTimeoffMappedArrayOfHrisTimeoff5([]shared.HrisTimeoff5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisTimeoffMapped.Type {
	case shared.HrisTimeoffMappedTypeMapOfAny:
		// hrisTimeoffMapped.MapOfAny is populated
	case shared.HrisTimeoffMappedTypeStr:
		// hrisTimeoffMapped.Str is populated
	case shared.HrisTimeoffMappedTypeNumber:
		// hrisTimeoffMapped.Number is populated
	case shared.HrisTimeoffMappedTypeBoolean:
		// hrisTimeoffMapped.Boolean is populated
	case shared.HrisTimeoffMappedTypeArrayOfHrisTimeoff5:
		// hrisTimeoffMapped.ArrayOfHrisTimeoff5 is populated
}
```
