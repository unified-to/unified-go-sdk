# CrmEventMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
crmEventMapped := shared.CreateCrmEventMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
crmEventMapped := shared.CreateCrmEventMappedStr(string{/* values here */})
```

### 

```go
crmEventMapped := shared.CreateCrmEventMappedNumber(float64{/* values here */})
```

### 

```go
crmEventMapped := shared.CreateCrmEventMappedBoolean(bool{/* values here */})
```

### 

```go
crmEventMapped := shared.CreateCrmEventMappedArrayOfCrmEvent5([]shared.CrmEvent5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch crmEventMapped.Type {
	case shared.CrmEventMappedTypeMapOfAny:
		// crmEventMapped.MapOfAny is populated
	case shared.CrmEventMappedTypeStr:
		// crmEventMapped.Str is populated
	case shared.CrmEventMappedTypeNumber:
		// crmEventMapped.Number is populated
	case shared.CrmEventMappedTypeBoolean:
		// crmEventMapped.Boolean is populated
	case shared.CrmEventMappedTypeArrayOfCrmEvent5:
		// crmEventMapped.ArrayOfCrmEvent5 is populated
}
```
