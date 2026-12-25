# CommerceSaleschannelMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
commerceSaleschannelMapped := shared.CreateCommerceSaleschannelMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
commerceSaleschannelMapped := shared.CreateCommerceSaleschannelMappedStr(string{/* values here */})
```

### 

```go
commerceSaleschannelMapped := shared.CreateCommerceSaleschannelMappedNumber(float64{/* values here */})
```

### 

```go
commerceSaleschannelMapped := shared.CreateCommerceSaleschannelMappedBoolean(bool{/* values here */})
```

### 

```go
commerceSaleschannelMapped := shared.CreateCommerceSaleschannelMappedArrayOfCommerceSaleschannel5([]shared.CommerceSaleschannel5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch commerceSaleschannelMapped.Type {
	case shared.CommerceSaleschannelMappedTypeMapOfAny:
		// commerceSaleschannelMapped.MapOfAny is populated
	case shared.CommerceSaleschannelMappedTypeStr:
		// commerceSaleschannelMapped.Str is populated
	case shared.CommerceSaleschannelMappedTypeNumber:
		// commerceSaleschannelMapped.Number is populated
	case shared.CommerceSaleschannelMappedTypeBoolean:
		// commerceSaleschannelMapped.Boolean is populated
	case shared.CommerceSaleschannelMappedTypeArrayOfCommerceSaleschannel5:
		// commerceSaleschannelMapped.ArrayOfCommerceSaleschannel5 is populated
}
```
