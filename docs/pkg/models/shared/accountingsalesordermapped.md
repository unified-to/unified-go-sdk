# AccountingSalesorderMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingSalesorderMapped := shared.CreateAccountingSalesorderMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingSalesorderMapped := shared.CreateAccountingSalesorderMappedStr(string{/* values here */})
```

### 

```go
accountingSalesorderMapped := shared.CreateAccountingSalesorderMappedNumber(float64{/* values here */})
```

### 

```go
accountingSalesorderMapped := shared.CreateAccountingSalesorderMappedBoolean(bool{/* values here */})
```

### 

```go
accountingSalesorderMapped := shared.CreateAccountingSalesorderMappedArrayOfAccountingSalesorder5([]shared.AccountingSalesorder5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingSalesorderMapped.Type {
	case shared.AccountingSalesorderMappedTypeMapOfAny:
		// accountingSalesorderMapped.MapOfAny is populated
	case shared.AccountingSalesorderMappedTypeStr:
		// accountingSalesorderMapped.Str is populated
	case shared.AccountingSalesorderMappedTypeNumber:
		// accountingSalesorderMapped.Number is populated
	case shared.AccountingSalesorderMappedTypeBoolean:
		// accountingSalesorderMapped.Boolean is populated
	case shared.AccountingSalesorderMappedTypeArrayOfAccountingSalesorder5:
		// accountingSalesorderMapped.ArrayOfAccountingSalesorder5 is populated
}
```
