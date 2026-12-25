# PropertyLeaseMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyLeaseMapped := shared.CreatePropertyLeaseMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyLeaseMapped := shared.CreatePropertyLeaseMappedStr(string{/* values here */})
```

### 

```go
propertyLeaseMapped := shared.CreatePropertyLeaseMappedNumber(float64{/* values here */})
```

### 

```go
propertyLeaseMapped := shared.CreatePropertyLeaseMappedBoolean(bool{/* values here */})
```

### 

```go
propertyLeaseMapped := shared.CreatePropertyLeaseMappedArrayOfPropertyLease5([]shared.PropertyLease5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyLeaseMapped.Type {
	case shared.PropertyLeaseMappedTypeMapOfAny:
		// propertyLeaseMapped.MapOfAny is populated
	case shared.PropertyLeaseMappedTypeStr:
		// propertyLeaseMapped.Str is populated
	case shared.PropertyLeaseMappedTypeNumber:
		// propertyLeaseMapped.Number is populated
	case shared.PropertyLeaseMappedTypeBoolean:
		// propertyLeaseMapped.Boolean is populated
	case shared.PropertyLeaseMappedTypeArrayOfPropertyLease5:
		// propertyLeaseMapped.ArrayOfPropertyLease5 is populated
}
```
