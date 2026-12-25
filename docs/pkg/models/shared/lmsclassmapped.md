# LmsClassMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
lmsClassMapped := shared.CreateLmsClassMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
lmsClassMapped := shared.CreateLmsClassMappedStr(string{/* values here */})
```

### 

```go
lmsClassMapped := shared.CreateLmsClassMappedNumber(float64{/* values here */})
```

### 

```go
lmsClassMapped := shared.CreateLmsClassMappedBoolean(bool{/* values here */})
```

### 

```go
lmsClassMapped := shared.CreateLmsClassMappedArrayOfLmsClass5([]shared.LmsClass5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch lmsClassMapped.Type {
	case shared.LmsClassMappedTypeMapOfAny:
		// lmsClassMapped.MapOfAny is populated
	case shared.LmsClassMappedTypeStr:
		// lmsClassMapped.Str is populated
	case shared.LmsClassMappedTypeNumber:
		// lmsClassMapped.Number is populated
	case shared.LmsClassMappedTypeBoolean:
		// lmsClassMapped.Boolean is populated
	case shared.LmsClassMappedTypeArrayOfLmsClass5:
		// lmsClassMapped.ArrayOfLmsClass5 is populated
}
```
