# KmsSpaceMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
kmsSpaceMapped := shared.CreateKmsSpaceMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
kmsSpaceMapped := shared.CreateKmsSpaceMappedStr(string{/* values here */})
```

### 

```go
kmsSpaceMapped := shared.CreateKmsSpaceMappedNumber(float64{/* values here */})
```

### 

```go
kmsSpaceMapped := shared.CreateKmsSpaceMappedBoolean(bool{/* values here */})
```

### 

```go
kmsSpaceMapped := shared.CreateKmsSpaceMappedArrayOfKmsSpace5([]shared.KmsSpace5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch kmsSpaceMapped.Type {
	case shared.KmsSpaceMappedTypeMapOfAny:
		// kmsSpaceMapped.MapOfAny is populated
	case shared.KmsSpaceMappedTypeStr:
		// kmsSpaceMapped.Str is populated
	case shared.KmsSpaceMappedTypeNumber:
		// kmsSpaceMapped.Number is populated
	case shared.KmsSpaceMappedTypeBoolean:
		// kmsSpaceMapped.Boolean is populated
	case shared.KmsSpaceMappedTypeArrayOfKmsSpace5:
		// kmsSpaceMapped.ArrayOfKmsSpace5 is populated
}
```
