# CrmTaxonomyMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
crmTaxonomyMapped := shared.CreateCrmTaxonomyMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
crmTaxonomyMapped := shared.CreateCrmTaxonomyMappedStr(string{/* values here */})
```

### 

```go
crmTaxonomyMapped := shared.CreateCrmTaxonomyMappedNumber(float64{/* values here */})
```

### 

```go
crmTaxonomyMapped := shared.CreateCrmTaxonomyMappedBoolean(bool{/* values here */})
```

### 

```go
crmTaxonomyMapped := shared.CreateCrmTaxonomyMappedArrayOfCrmTaxonomy5([]shared.CrmTaxonomy5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch crmTaxonomyMapped.Type {
	case shared.CrmTaxonomyMappedTypeMapOfAny:
		// crmTaxonomyMapped.MapOfAny is populated
	case shared.CrmTaxonomyMappedTypeStr:
		// crmTaxonomyMapped.Str is populated
	case shared.CrmTaxonomyMappedTypeNumber:
		// crmTaxonomyMapped.Number is populated
	case shared.CrmTaxonomyMappedTypeBoolean:
		// crmTaxonomyMapped.Boolean is populated
	case shared.CrmTaxonomyMappedTypeArrayOfCrmTaxonomy5:
		// crmTaxonomyMapped.ArrayOfCrmTaxonomy5 is populated
}
```
