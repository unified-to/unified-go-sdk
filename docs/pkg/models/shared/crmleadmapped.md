# CrmLeadMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
crmLeadMapped := shared.CreateCrmLeadMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
crmLeadMapped := shared.CreateCrmLeadMappedStr(string{/* values here */})
```

### 

```go
crmLeadMapped := shared.CreateCrmLeadMappedNumber(float64{/* values here */})
```

### 

```go
crmLeadMapped := shared.CreateCrmLeadMappedBoolean(bool{/* values here */})
```

### 

```go
crmLeadMapped := shared.CreateCrmLeadMappedArrayOfCrmLead5([]shared.CrmLead5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch crmLeadMapped.Type {
	case shared.CrmLeadMappedTypeMapOfAny:
		// crmLeadMapped.MapOfAny is populated
	case shared.CrmLeadMappedTypeStr:
		// crmLeadMapped.Str is populated
	case shared.CrmLeadMappedTypeNumber:
		// crmLeadMapped.Number is populated
	case shared.CrmLeadMappedTypeBoolean:
		// crmLeadMapped.Boolean is populated
	case shared.CrmLeadMappedTypeArrayOfCrmLead5:
		// crmLeadMapped.ArrayOfCrmLead5 is populated
}
```
