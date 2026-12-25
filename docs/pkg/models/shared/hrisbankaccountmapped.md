# HrisBankaccountMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
hrisBankaccountMapped := shared.CreateHrisBankaccountMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
hrisBankaccountMapped := shared.CreateHrisBankaccountMappedStr(string{/* values here */})
```

### 

```go
hrisBankaccountMapped := shared.CreateHrisBankaccountMappedNumber(float64{/* values here */})
```

### 

```go
hrisBankaccountMapped := shared.CreateHrisBankaccountMappedBoolean(bool{/* values here */})
```

### 

```go
hrisBankaccountMapped := shared.CreateHrisBankaccountMappedArrayOfHrisBankaccount5([]shared.HrisBankaccount5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisBankaccountMapped.Type {
	case shared.HrisBankaccountMappedTypeMapOfAny:
		// hrisBankaccountMapped.MapOfAny is populated
	case shared.HrisBankaccountMappedTypeStr:
		// hrisBankaccountMapped.Str is populated
	case shared.HrisBankaccountMappedTypeNumber:
		// hrisBankaccountMapped.Number is populated
	case shared.HrisBankaccountMappedTypeBoolean:
		// hrisBankaccountMapped.Boolean is populated
	case shared.HrisBankaccountMappedTypeArrayOfHrisBankaccount5:
		// hrisBankaccountMapped.ArrayOfHrisBankaccount5 is populated
}
```
