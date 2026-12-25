# UcCommentMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
ucCommentMapped := shared.CreateUcCommentMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
ucCommentMapped := shared.CreateUcCommentMappedStr(string{/* values here */})
```

### 

```go
ucCommentMapped := shared.CreateUcCommentMappedNumber(float64{/* values here */})
```

### 

```go
ucCommentMapped := shared.CreateUcCommentMappedBoolean(bool{/* values here */})
```

### 

```go
ucCommentMapped := shared.CreateUcCommentMappedArrayOfUcComment5([]shared.UcComment5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch ucCommentMapped.Type {
	case shared.UcCommentMappedTypeMapOfAny:
		// ucCommentMapped.MapOfAny is populated
	case shared.UcCommentMappedTypeStr:
		// ucCommentMapped.Str is populated
	case shared.UcCommentMappedTypeNumber:
		// ucCommentMapped.Number is populated
	case shared.UcCommentMappedTypeBoolean:
		// ucCommentMapped.Boolean is populated
	case shared.UcCommentMappedTypeArrayOfUcComment5:
		// ucCommentMapped.ArrayOfUcComment5 is populated
}
```
