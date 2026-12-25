# AccountingSalesreceiptMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingSalesreceiptMapped := shared.CreateAccountingSalesreceiptMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingSalesreceiptMapped := shared.CreateAccountingSalesreceiptMappedStr(string{/* values here */})
```

### 

```go
accountingSalesreceiptMapped := shared.CreateAccountingSalesreceiptMappedNumber(float64{/* values here */})
```

### 

```go
accountingSalesreceiptMapped := shared.CreateAccountingSalesreceiptMappedBoolean(bool{/* values here */})
```

### 

```go
accountingSalesreceiptMapped := shared.CreateAccountingSalesreceiptMappedArrayOfAccountingSalesreceipt5([]shared.AccountingSalesreceipt5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingSalesreceiptMapped.Type {
	case shared.AccountingSalesreceiptMappedTypeMapOfAny:
		// accountingSalesreceiptMapped.MapOfAny is populated
	case shared.AccountingSalesreceiptMappedTypeStr:
		// accountingSalesreceiptMapped.Str is populated
	case shared.AccountingSalesreceiptMappedTypeNumber:
		// accountingSalesreceiptMapped.Number is populated
	case shared.AccountingSalesreceiptMappedTypeBoolean:
		// accountingSalesreceiptMapped.Boolean is populated
	case shared.AccountingSalesreceiptMappedTypeArrayOfAccountingSalesreceipt5:
		// accountingSalesreceiptMapped.ArrayOfAccountingSalesreceipt5 is populated
}
```
