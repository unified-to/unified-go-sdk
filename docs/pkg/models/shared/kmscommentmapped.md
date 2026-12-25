# KmsCommentMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
kmsCommentMapped := shared.CreateKmsCommentMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
kmsCommentMapped := shared.CreateKmsCommentMappedStr(string{/* values here */})
```

### 

```go
kmsCommentMapped := shared.CreateKmsCommentMappedNumber(float64{/* values here */})
```

### 

```go
kmsCommentMapped := shared.CreateKmsCommentMappedBoolean(bool{/* values here */})
```

### 

```go
kmsCommentMapped := shared.CreateKmsCommentMappedArrayOfKmsComment5([]shared.KmsComment5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch kmsCommentMapped.Type {
	case shared.KmsCommentMappedTypeMapOfAny:
		// kmsCommentMapped.MapOfAny is populated
	case shared.KmsCommentMappedTypeStr:
		// kmsCommentMapped.Str is populated
	case shared.KmsCommentMappedTypeNumber:
		// kmsCommentMapped.Number is populated
	case shared.KmsCommentMappedTypeBoolean:
		// kmsCommentMapped.Boolean is populated
	case shared.KmsCommentMappedTypeArrayOfKmsComment5:
		// kmsCommentMapped.ArrayOfKmsComment5 is populated
}
```
