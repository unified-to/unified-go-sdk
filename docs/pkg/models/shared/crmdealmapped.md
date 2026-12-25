# CrmDealMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
crmDealMapped := shared.CreateCrmDealMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
crmDealMapped := shared.CreateCrmDealMappedStr(string{/* values here */})
```

### 

```go
crmDealMapped := shared.CreateCrmDealMappedNumber(float64{/* values here */})
```

### 

```go
crmDealMapped := shared.CreateCrmDealMappedBoolean(bool{/* values here */})
```

### 

```go
crmDealMapped := shared.CreateCrmDealMappedArrayOfCrmDeal5([]shared.CrmDeal5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch crmDealMapped.Type {
	case shared.CrmDealMappedTypeMapOfAny:
		// crmDealMapped.MapOfAny is populated
	case shared.CrmDealMappedTypeStr:
		// crmDealMapped.Str is populated
	case shared.CrmDealMappedTypeNumber:
		// crmDealMapped.Number is populated
	case shared.CrmDealMappedTypeBoolean:
		// crmDealMapped.Boolean is populated
	case shared.CrmDealMappedTypeArrayOfCrmDeal5:
		// crmDealMapped.ArrayOfCrmDeal5 is populated
}
```
