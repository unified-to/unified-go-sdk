# CrmCompanyMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
crmCompanyMapped := shared.CreateCrmCompanyMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
crmCompanyMapped := shared.CreateCrmCompanyMappedStr(string{/* values here */})
```

### 

```go
crmCompanyMapped := shared.CreateCrmCompanyMappedNumber(float64{/* values here */})
```

### 

```go
crmCompanyMapped := shared.CreateCrmCompanyMappedBoolean(bool{/* values here */})
```

### 

```go
crmCompanyMapped := shared.CreateCrmCompanyMappedArrayOfCrmCompany5([]shared.CrmCompany5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch crmCompanyMapped.Type {
	case shared.CrmCompanyMappedTypeMapOfAny:
		// crmCompanyMapped.MapOfAny is populated
	case shared.CrmCompanyMappedTypeStr:
		// crmCompanyMapped.Str is populated
	case shared.CrmCompanyMappedTypeNumber:
		// crmCompanyMapped.Number is populated
	case shared.CrmCompanyMappedTypeBoolean:
		// crmCompanyMapped.Boolean is populated
	case shared.CrmCompanyMappedTypeArrayOfCrmCompany5:
		// crmCompanyMapped.ArrayOfCrmCompany5 is populated
}
```
