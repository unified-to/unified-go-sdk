# KmsPageMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
kmsPageMapped := shared.CreateKmsPageMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
kmsPageMapped := shared.CreateKmsPageMappedStr(string{/* values here */})
```

### 

```go
kmsPageMapped := shared.CreateKmsPageMappedNumber(float64{/* values here */})
```

### 

```go
kmsPageMapped := shared.CreateKmsPageMappedBoolean(bool{/* values here */})
```

### 

```go
kmsPageMapped := shared.CreateKmsPageMappedArrayOfKmsPage5([]shared.KmsPage5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch kmsPageMapped.Type {
	case shared.KmsPageMappedTypeMapOfAny:
		// kmsPageMapped.MapOfAny is populated
	case shared.KmsPageMappedTypeStr:
		// kmsPageMapped.Str is populated
	case shared.KmsPageMappedTypeNumber:
		// kmsPageMapped.Number is populated
	case shared.KmsPageMappedTypeBoolean:
		// kmsPageMapped.Boolean is populated
	case shared.KmsPageMappedTypeArrayOfKmsPage5:
		// kmsPageMapped.ArrayOfKmsPage5 is populated
}
```
