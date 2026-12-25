# GenaiOrganizationMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
genaiOrganizationMapped := shared.CreateGenaiOrganizationMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
genaiOrganizationMapped := shared.CreateGenaiOrganizationMappedStr(string{/* values here */})
```

### 

```go
genaiOrganizationMapped := shared.CreateGenaiOrganizationMappedNumber(float64{/* values here */})
```

### 

```go
genaiOrganizationMapped := shared.CreateGenaiOrganizationMappedBoolean(bool{/* values here */})
```

### 

```go
genaiOrganizationMapped := shared.CreateGenaiOrganizationMappedArrayOfGenaiOrganization5([]shared.GenaiOrganization5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch genaiOrganizationMapped.Type {
	case shared.GenaiOrganizationMappedTypeMapOfAny:
		// genaiOrganizationMapped.MapOfAny is populated
	case shared.GenaiOrganizationMappedTypeStr:
		// genaiOrganizationMapped.Str is populated
	case shared.GenaiOrganizationMappedTypeNumber:
		// genaiOrganizationMapped.Number is populated
	case shared.GenaiOrganizationMappedTypeBoolean:
		// genaiOrganizationMapped.Boolean is populated
	case shared.GenaiOrganizationMappedTypeArrayOfGenaiOrganization5:
		// genaiOrganizationMapped.ArrayOfGenaiOrganization5 is populated
}
```
