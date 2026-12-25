# LmsContentMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
lmsContentMapped := shared.CreateLmsContentMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
lmsContentMapped := shared.CreateLmsContentMappedStr(string{/* values here */})
```

### 

```go
lmsContentMapped := shared.CreateLmsContentMappedNumber(float64{/* values here */})
```

### 

```go
lmsContentMapped := shared.CreateLmsContentMappedBoolean(bool{/* values here */})
```

### 

```go
lmsContentMapped := shared.CreateLmsContentMappedArrayOfLmsContent5([]shared.LmsContent5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch lmsContentMapped.Type {
	case shared.LmsContentMappedTypeMapOfAny:
		// lmsContentMapped.MapOfAny is populated
	case shared.LmsContentMappedTypeStr:
		// lmsContentMapped.Str is populated
	case shared.LmsContentMappedTypeNumber:
		// lmsContentMapped.Number is populated
	case shared.LmsContentMappedTypeBoolean:
		// lmsContentMapped.Boolean is populated
	case shared.LmsContentMappedTypeArrayOfLmsContent5:
		// lmsContentMapped.ArrayOfLmsContent5 is populated
}
```
