# UcContactMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
ucContactMapped := shared.CreateUcContactMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
ucContactMapped := shared.CreateUcContactMappedStr(string{/* values here */})
```

### 

```go
ucContactMapped := shared.CreateUcContactMappedNumber(float64{/* values here */})
```

### 

```go
ucContactMapped := shared.CreateUcContactMappedBoolean(bool{/* values here */})
```

### 

```go
ucContactMapped := shared.CreateUcContactMappedArrayOfUcContact5([]shared.UcContact5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch ucContactMapped.Type {
	case shared.UcContactMappedTypeMapOfAny:
		// ucContactMapped.MapOfAny is populated
	case shared.UcContactMappedTypeStr:
		// ucContactMapped.Str is populated
	case shared.UcContactMappedTypeNumber:
		// ucContactMapped.Number is populated
	case shared.UcContactMappedTypeBoolean:
		// ucContactMapped.Boolean is populated
	case shared.UcContactMappedTypeArrayOfUcContact5:
		// ucContactMapped.ArrayOfUcContact5 is populated
}
```
