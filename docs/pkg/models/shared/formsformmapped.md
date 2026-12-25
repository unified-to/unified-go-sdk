# FormsFormMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
formsFormMapped := shared.CreateFormsFormMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
formsFormMapped := shared.CreateFormsFormMappedStr(string{/* values here */})
```

### 

```go
formsFormMapped := shared.CreateFormsFormMappedNumber(float64{/* values here */})
```

### 

```go
formsFormMapped := shared.CreateFormsFormMappedBoolean(bool{/* values here */})
```

### 

```go
formsFormMapped := shared.CreateFormsFormMappedArrayOfFormsForm5([]shared.FormsForm5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch formsFormMapped.Type {
	case shared.FormsFormMappedTypeMapOfAny:
		// formsFormMapped.MapOfAny is populated
	case shared.FormsFormMappedTypeStr:
		// formsFormMapped.Str is populated
	case shared.FormsFormMappedTypeNumber:
		// formsFormMapped.Number is populated
	case shared.FormsFormMappedTypeBoolean:
		// formsFormMapped.Boolean is populated
	case shared.FormsFormMappedTypeArrayOfFormsForm5:
		// formsFormMapped.ArrayOfFormsForm5 is populated
}
```
