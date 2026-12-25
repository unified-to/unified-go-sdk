# RepoOrganizationMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
repoOrganizationMapped := shared.CreateRepoOrganizationMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
repoOrganizationMapped := shared.CreateRepoOrganizationMappedStr(string{/* values here */})
```

### 

```go
repoOrganizationMapped := shared.CreateRepoOrganizationMappedNumber(float64{/* values here */})
```

### 

```go
repoOrganizationMapped := shared.CreateRepoOrganizationMappedBoolean(bool{/* values here */})
```

### 

```go
repoOrganizationMapped := shared.CreateRepoOrganizationMappedArrayOfRepoOrganization5([]shared.RepoOrganization5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch repoOrganizationMapped.Type {
	case shared.RepoOrganizationMappedTypeMapOfAny:
		// repoOrganizationMapped.MapOfAny is populated
	case shared.RepoOrganizationMappedTypeStr:
		// repoOrganizationMapped.Str is populated
	case shared.RepoOrganizationMappedTypeNumber:
		// repoOrganizationMapped.Number is populated
	case shared.RepoOrganizationMappedTypeBoolean:
		// repoOrganizationMapped.Boolean is populated
	case shared.RepoOrganizationMappedTypeArrayOfRepoOrganization5:
		// repoOrganizationMapped.ArrayOfRepoOrganization5 is populated
}
```
