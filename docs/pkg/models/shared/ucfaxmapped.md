# UcFaxMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
ucFaxMapped := shared.CreateUcFaxMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
ucFaxMapped := shared.CreateUcFaxMappedStr(string{/* values here */})
```

### 

```go
ucFaxMapped := shared.CreateUcFaxMappedNumber(float64{/* values here */})
```

### 

```go
ucFaxMapped := shared.CreateUcFaxMappedBoolean(bool{/* values here */})
```

### 

```go
ucFaxMapped := shared.CreateUcFaxMappedArrayOfUcFax5([]shared.UcFax5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch ucFaxMapped.Type {
	case shared.UcFaxMappedTypeMapOfAny:
		// ucFaxMapped.MapOfAny is populated
	case shared.UcFaxMappedTypeStr:
		// ucFaxMapped.Str is populated
	case shared.UcFaxMappedTypeNumber:
		// ucFaxMapped.Number is populated
	case shared.UcFaxMappedTypeBoolean:
		// ucFaxMapped.Boolean is populated
	case shared.UcFaxMappedTypeArrayOfUcFax5:
		// ucFaxMapped.ArrayOfUcFax5 is populated
}
```
