# CrmContactMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
crmContactMapped := shared.CreateCrmContactMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
crmContactMapped := shared.CreateCrmContactMappedStr(string{/* values here */})
```

### 

```go
crmContactMapped := shared.CreateCrmContactMappedNumber(float64{/* values here */})
```

### 

```go
crmContactMapped := shared.CreateCrmContactMappedBoolean(bool{/* values here */})
```

### 

```go
crmContactMapped := shared.CreateCrmContactMappedArrayOfCrmContact5([]shared.CrmContact5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch crmContactMapped.Type {
	case shared.CrmContactMappedTypeMapOfAny:
		// crmContactMapped.MapOfAny is populated
	case shared.CrmContactMappedTypeStr:
		// crmContactMapped.Str is populated
	case shared.CrmContactMappedTypeNumber:
		// crmContactMapped.Number is populated
	case shared.CrmContactMappedTypeBoolean:
		// crmContactMapped.Boolean is populated
	case shared.CrmContactMappedTypeArrayOfCrmContact5:
		// crmContactMapped.ArrayOfCrmContact5 is populated
}
```
